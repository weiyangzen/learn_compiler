# Research: sources/llvm-project/third-party/boost-math/include/boost/math/optimization/random_search.hpp

## Purpose

This header implements a bounded parallel random-search optimizer in `boost::math::optimization`. It repeatedly samples uniformly within caller-provided bounds, evaluates a cost function, tracks the best non-NaN result, and stops on a function-call budget, cancellation, or target-value attainment.

## Important APIs/Data Structures

- `random_search_parameters<ArgumentContainer>` stores lower and upper bounds, `max_function_calls`, optional `initial_guess`, and `threads`. The default function-call budget scales with `std::thread::hardware_concurrency()`.
- `validate_random_search_parameters` checks bounds, optional initial guess validity, and nonzero thread count.
- `random_search<Func, URBG>` is the main entry point. It accepts a cost function, immutable parameters, a seeding generator, optional target value, optional cancellation flag, optional current-minimum atomic, and optional query log.
- Runtime state includes atomic `target_attained`, atomic `lowest_cost`, shared `best_vector`, mutex `mt`, thread pool, atomic `function_calls`, and per-thread `local_queries` buffers.

## Control Flow

The function validates parameters and prepares an initially NaN-filled `best_vector` when the container supports `resize`. If an initial guess is supplied, it evaluates it once and seeds `lowest_cost`, `best_vector`, and `current_minimum_cost` when the result is not NaN.

It then creates `params.threads` worker threads. Each worker receives a seed from the caller's generator, constructs a local URBG, repeatedly samples a trial vector coordinate-by-coordinate from independent uniform `[0, 1]` draws scaled into the configured bounds, evaluates the trial, and increments the global function-call counter. NaN costs are ignored. Better costs update the atomic lowest cost and optional current-minimum observer; the shared best vector is replaced under a mutex. Query logging is buffered per thread and merged into the shared query vector at thread exit. Workers stop when the call budget is reached, cancellation is requested, or any worker attains the target value.

After all threads join, the function returns `best_vector`.

## Dependencies

The header includes `boost/math/optimization/detail/common.hpp` for bound and initial-guess validation plus the `has_resize_v` container trait. It uses standard atomics, math helpers, limits, mutexes, random distributions, exceptions, streams, threads, pairs, and vectors.

## Integration Points

Callers provide an indexable bounded argument container, a cost function invocable with that container, and a URBG that can be constructed from a seed produced by the caller-owned generator. The optional `cancellation` pointer lets external orchestration stop a running search. `current_minimum_cost` provides low-overhead progress visibility. `queries` allows downstream diagnostics or benchmarking to inspect evaluated points and costs.

## Risks

- `function_calls < max_function_calls` is checked before worker evaluation and incremented afterward, so parallel workers may slightly overshoot the nominal budget.
- `lowest_cost` is an atomic value, but the compare-then-store update is not a compare-exchange loop. Racing workers can overwrite progress observations out of order, while `best_vector` updates are only protected after the comparison.
- The cost function is executed concurrently and must be thread-safe.
- The initial guess evaluation is not counted in `function_calls` and is not appended to `queries`, which may surprise callers treating the budget or query log as exhaustive.
- Shared query merging inserts each thread's local records at `queries->begin()`, so global query order is neither chronological nor stable across scheduling.
- If no finite non-NaN cost is found and no valid initial guess is supplied, the returned `best_vector` remains default or NaN-filled depending on container capabilities.

## Test/Build Signals

As a header-only template, build coverage depends on concrete instantiations. Tests should cover parameter validation, deterministic seeded behavior with one thread, multi-threaded budget behavior, cancellation, target-value stopping, initial guess handling, NaN cost rejection, query collection, and progress updates. Thread sanitizer or stress tests would be useful around best-cost updates and query merging because the implementation relies on atomics plus a mutex rather than a single synchronized best-state object.
