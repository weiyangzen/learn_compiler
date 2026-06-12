# Research: sources/llvm-project/third-party/boost-math/include/boost/math/optimization/differential_evolution.hpp

## Purpose

This header implements a header-only Differential Evolution optimizer in `boost::math::optimization`. It is intended for bounded continuous global optimization, using a population of candidate argument containers, mutation/crossover, greedy selection, and optional parallel evaluation. The implementation cites the Storn and Price differential evolution method and returns the best candidate from the final population.

## Important APIs and Data Structures

- `differential_evolution_parameters<ArgumentContainer>` holds `lower_bounds`, `upper_bounds`, `mutation_factor`, `crossover_probability`, population size `NP`, `max_generations`, optional `initial_guess`, and `threads`.
- `validate_differential_evolution_parameters(params)` validates bounds, minimum population size, mutation factor, generation count, optional initial guess, and nonzero thread count.
- `differential_evolution(cost_function, params, gen, target_value, cancellation, current_minimum_cost, queries)` runs the optimizer and returns an `ArgumentContainer`.
- Population state is stored as `std::vector<ArgumentContainer> population`, `std::vector<ArgumentContainer> trial_vectors`, and `std::vector<ResultType> cost`.
- Per-thread random engines are stored in `std::vector<URBG> thread_generators`, seeded from the caller-provided generator.
- `updated_indices` marks accepted trial vectors so population replacement occurs after worker threads join.

## Control Flow

The optimizer validates parameters, samples the initial population uniformly within bounds using `detail::random_initial_population`, and optionally installs the initial guess as population member zero. It evaluates the initial population in a pool of `threads` workers by striding each worker over population indices. Each evaluation updates the cost vector, optional current minimum, optional query log, and target-attained flag.

For each generation, the outer loop exits early on cancellation or target attainment. It launches worker threads again, each using its thread-local generator. For a population member `i`, the worker chooses distinct indices `r1`, `r2`, and `r3`, forms trial coordinates from `population[r1] + F * (population[r2] - population[r3])`, applies binomial crossover with at least one forced changed coordinate, clamps trial coordinates to the finite bounds, and evaluates the trial vector. Non-NaN trial costs replace the existing cost if they improve it or if the existing cost is NaN. Replacements are marked in `updated_indices`; after all threads join, the main thread copies accepted trial vectors back into the population and clears the markers.

At the end, the implementation finds the minimum cost with `std::min_element` and returns the corresponding population member.

## Dependencies

- Includes `boost/math/optimization/detail/common.hpp` for shared validation, initial population generation, and resize detection.
- Uses `<atomic>`, `<cmath>`, `<limits>`, `<mutex>`, `<random>`, `<sstream>`, `<stdexcept>`, `<thread>`, `<utility>`, and `<vector>`.
- Uses C++ standard threading directly; the cost function must be safe to call concurrently.
- Requires `ArgumentContainer` to provide `value_type`, `size()`, `operator[]`, and either `resize()` or a fixed size matching the problem dimension.

## Integration Points

- Designed as a generic optimizer callable with user cost functions and vector-like argument containers.
- Shares bounded-domain behavior with CMA-ES through `detail/common.hpp`.
- Exposes progress through optional `current_minimum_cost`, cancellation through an optional atomic flag, and detailed evaluation capture through the optional `queries` vector.
- The `threads` parameter defaults to `std::thread::hardware_concurrency()` and is validated to be nonzero, so callers on platforms returning zero must override it.

## Risks

- `crossover_probability` is not validated. Values outside `[0, 1]` compile and produce surprising behavior because the comparison uses a uniform `[0,1]` draw.
- `current_minimum_cost` is read and written from multiple threads through separate comparison and assignment operations, so progress reporting can race logically even though each atomic operation is individually safe.
- `target_attained` is an atomic flag but workers may continue briefly after another worker reaches the target.
- The random index selection uses `tlg() % NP`, which can introduce modulo bias depending on the generator.
- `updated_indices` entries are written by separate workers for disjoint `i` values; this is intended to avoid `std::vector<bool>`, but the vector still relies on no duplicate ownership of indices.
- If all initial costs are NaN and no trial improves them, `std::min_element` over NaNs may return an arbitrary first element rather than a meaningful best candidate.
- The initial population evaluation ignores cancellation until after the initial thread pool finishes.

## Test and Build Signals

- Compile tests should instantiate with a resizable vector container and a fixed-size container.
- Validation tests should cover invalid bounds, `NP < 4`, invalid mutation factor values, zero generations, invalid initial guess, and zero threads.
- A deterministic sphere-function test should show improvement under a fixed seed and verify the result remains within bounds after clamping.
- Parallel tests should run with `threads = 1` and multiple threads, with thread-safe query logging enabled.
- Cancellation and target-value tests should verify early exit behavior and that the returned candidate is from the maintained population.
- Robustness tests should include NaN-producing cost functions and out-of-range crossover probabilities to document current behavior or motivate future validation.
