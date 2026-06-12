# Research: sources/llvm-project/third-party/boost-math/include/boost/math/optimization/jso.hpp

## Purpose

This header implements Boost.Math's jSO single-objective real-parameter optimizer in `boost::math::optimization`. The implementation follows the 2017 jSO differential-evolution variant, with comments documenting where it intentionally diverges from the paper or follows the reference implementation. It exposes parameter validation and a templated optimizer entry point that searches bounded real-valued vectors for a low-cost result.

## Important APIs/Data Structures

- `jso_parameters<ArgumentContainer>` stores `lower_bounds`, `upper_bounds`, optional `initial_population_size`, optional `max_function_evaluations`, `threads`, and an optional `initial_guess` pointer. `ArgumentContainer::value_type` is treated as the coordinate type.
- `validate_jso_parameters` validates thread count, bounds, initial population size, population/thread relationship, and initial guess bounds. It also fills default population and evaluation limits when callers leave them as zero.
- `jso<Func, URBG>` is the main optimizer. It accepts a cost function, mutable parameters, a random generator, optional target value, optional cancellation flag, optional current-minimum observer, and optional query log.
- Internal vectors model the optimizer state: `population`, `cost`, `archive`, sorted `indices`, successful crossover/scale memories `S_CR` and `S_F`, improvement weights `delta_f`, and historical memories `M_CR` and `M_F`.

## Control Flow

Validation runs first and mutates defaults into `jso_params`. The function then creates a random initial population through `detail::random_initial_population`, substitutes `initial_guess` into the first slot when provided, evaluates the entire initial population, updates optional observers, and records query history if requested.

The main loop performs one evolutionary generation at a time. For each individual, it chooses a memory slot, samples crossover probability and scale factor, applies early-stage jSO clamping rules, picks a p-best candidate and two distinct random donors from the current population plus archive, then creates a trial vector using current-to-p-best differential mutation with binomial crossover. Trial coordinates are clamped to the configured bounds before evaluation.

If a trial improves the individual, the code updates target/current-minimum state, records successful crossover and scale values, stores the displaced individual in the archive, and replaces the population member and cost. After each generation it recomputes best indices, updates historical memories with weighted Lehmer means when there were successful improvements, advances the circular memory index, checks target/cancellation/evaluation stop conditions, and performs linear population size reduction by erasing the worst indexed members. The returned value is the best surviving population member.

## Dependencies

The header depends on `boost/math/optimization/detail/common.hpp` for bound validation, initial guess validation, random population creation, best-index sorting, `has_resize_v`, and `weighted_lehmer_mean`. Standard dependencies include atomics, math functions, limits, random distributions, exceptions, streams, threads, type traits, utility pairs, and vectors.

## Integration Points

Callers integrate by choosing an indexable `ArgumentContainer` with `value_type`, `size`, and optionally `resize`, supplying lower and upper bounds of the same shape, and providing a cost function invocable with `ArgumentContainer`. The optimizer supports progress observation through `current_minimum_cost`, cancellation through `std::atomic<bool>`, and reproducibility through the caller-owned URBG. `queries` is an integration hook for diagnostics, replay, or benchmarking because it captures each evaluated vector and result.

## Risks

- `jso_params` is passed by non-const reference and validation mutates default fields, so callers should not assume zero-valued defaults remain zero after a call.
- The `threads` parameter is validated but not used to parallelize the implementation; it only affects validation and minimum population size. Users may expect runtime parallelism from the parameter name.
- The same caller-provided generator is used throughout the serial algorithm. This is reproducible but makes the function sensitive to URBG semantics and modulo bias from `gen() % n`.
- Trial coordinates are clamped at bounds rather than repaired by a differential-evolution-specific method, which can affect convergence near boundaries.
- `queries` is appended directly in the main loop without size limiting, so long optimization runs can consume large memory.
- The loop erasing worst individuals uses unsigned indices and assumes `new_population_size` is not greater than the current population. The preceding linear reduction formula and minimum population constraints are critical to avoid underflow-like behavior.

## Test/Build Signals

This is a header-only template implementation, so compile coverage comes from downstream translation units instantiating `jso` with concrete containers, objective result types, and URBGs. Useful tests should cover invalid bounds, zero threads, too-small population, thread count greater than population, initial guess validation, deterministic seeded optimization on a simple bounded function, target-value early exit, cancellation, query logging, and current-minimum updates. Builds should also exercise `BOOST_MATH_DEBUG_JSO` because the debug branch formats population and historical memory state.
