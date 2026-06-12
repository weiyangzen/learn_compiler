# Research: sources/llvm-project/third-party/boost-math/include/boost/math/optimization/cma_es.hpp

## Purpose

This header implements a header-only Covariance Matrix Adaptation Evolution Strategy optimizer in `boost::math::optimization`. It targets bounded continuous optimization problems, accepts a user cost function and random generator, and returns the best argument vector found before reaching a generation limit, target value, or cancellation flag. The implementation follows Nikolaus Hansen's CMA-ES notation and requires Eigen for dynamic vector and covariance matrix operations.

## Important APIs and Data Structures

- `cma_es_parameters<ArgumentContainer>` holds `lower_bounds`, `upper_bounds`, `max_generations`, optional `initial_guess`, optional `population_size`, and `learning_rate`.
- `validate_cma_es_parameters(params)` validates shared bounds, validates the optional initial guess, fills default population size from `4 + floor(3 * log(n))`, and checks positive finite learning rate.
- `cma_es(cost_function, params, gen, target_value, cancellation, current_minimum_cost, queries)` runs the optimizer and returns an `ArgumentContainer`.
- `ArgumentContainer` is expected to provide `value_type`, `size()`, indexing, and either `resize()` or a correct fixed default size.
- Eigen dynamic vectors/matrices represent evolution paths `p_c` and `p_sigma`, sampled normalized steps `ys`, covariance matrix `C`, eigenvectors `B`, and standard deviations `D`.
- Optional observability hooks are `current_minimum_cost`, an atomic updated with observed improvements, and `queries`, a vector of evaluated argument/cost pairs.

## Control Flow

The algorithm starts by validating parameters, deriving the problem dimension, initializing atomic status flags and the best vector, and allocating Eigen vectors. It calculates CMA-ES constants: parent count `mu`, log-based recombination weights, effective selection masses, learning rates, damping, and negative-weight scaling. The covariance matrix starts as identity, the mean vector is either the provided initial guess or one uniformly sampled point from `detail::random_initial_population`, and the initial cost initializes the best result when finite.

Each generation eigendecomposes the covariance matrix into `B` and square-rooted eigenvalues `D`, rejecting non-positive or NaN eigenvalues. For each population member, it samples a standard normal vector, maps it through `B * D`, forms a candidate `x = mean + sigma * y`, and resamples up to 50 times while the cost is NaN. Successful queries are optionally recorded, and improvements update the best vector, the atomic minimum, and the target-attained flag.

After evaluating the population, the algorithm sorts candidate indices with `detail::best_indices`, computes the weighted average step, updates the mean vector, adapts the conjugate evolution path and global step size `sigma`, updates the covariance evolution path, and applies rank-one plus rank-mu covariance updates with both positive and negative weights. The loop exits on cancellation, target attainment, or `max_generations`, then returns the best vector observed.

## Dependencies

- Includes `boost/math/optimization/detail/common.hpp` for bounds validation, initial guess validation, random initial population, `has_resize_v`, and best-index sorting.
- Requires `<Eigen/Dense>` at compile time and emits a preprocessor error if Eigen is unavailable.
- Uses `<atomic>`, `<cmath>`, `<limits>`, `<random>`, `<sstream>`, `<stdexcept>`, `<utility>`, and `<vector>`.
- Uses `boost/math/tools/assert.hpp` for internal mathematical invariants.

## Integration Points

- Intended to be called by user code as a generic optimizer over vector-like containers such as `std::vector<Real>` or fixed-size array-like containers.
- Shares validation and random-population behavior with `differential_evolution.hpp` through `detail/common.hpp`.
- The optional `queries` vector can feed logging, diagnostics, or replay tools, but CMA-ES writes to it serially because this implementation is single-threaded.
- The optional atomic cancellation and current-minimum pointers allow external orchestration code to monitor or stop a long optimization run.

## Risks

- The implementation samples candidates without clamping or otherwise enforcing bounds after the initial mean is chosen. Bounded validation ensures inputs are finite, but later candidates can leave the provided bounds unless the cost function rejects them.
- The default initial `sigma` uses only the first dimension's bound width, which can be poorly scaled for anisotropic search spaces or zero-width first dimensions.
- `target_value` defaults to NaN, but target attainment checks use `lowest_cost < target_value` without always guarding against NaN in every location; callers should pass a finite target only when early stopping is desired.
- If every candidate returns NaN repeatedly, the optimizer throws after 50 resamples for a candidate.
- `current_minimum_cost` is compared and assigned non-atomically as a compound operation; this implementation is single-threaded, but external readers should treat it as approximate progress reporting.
- The loop condition `generation++ < params.max_generations` means the exact number of iterations deserves test coverage around small `max_generations` values.

## Test and Build Signals

- Build must include Eigen; a missing Eigen installation causes a preprocessing failure before any tests can run.
- Compile tests should instantiate the optimizer with both resizable and fixed-size `ArgumentContainer` types.
- Validation tests should cover zero dimension, mismatched bounds, nonfinite bounds, invalid initial guesses, zero or negative learning rate, and default population sizing.
- Behavioral tests should optimize simple sphere/quadratic functions with a deterministic generator and assert the returned vector improves over the initial sample.
- Robustness tests should cover NaN-returning cost functions, cancellation before and during the loop, finite target-value early exit, and query logging.
