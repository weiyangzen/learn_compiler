# Research: sources/llvm-project/third-party/boost-math/include/boost/math/quadrature/naive_monte_carlo.hpp

## Purpose

This header provides a multi-threaded naive Monte Carlo integrator for multidimensional domains. It supports finite, half-infinite, and full-infinite bounds through variable transformations and exposes asynchronous progress/error feedback while worker threads sample random points.

## Important APIs/Data Structures

- `detail::limit_classification` classifies each dimension as finite, lower-infinite, upper-infinite, or double-infinite.
- `naive_monte_carlo<Real, F, RandomNumberGenerator, Policy>` requires `Real` to be trivially copyable because it stores `std::atomic<Real>` state.
- Constructor inputs include the integrand, vector bounds, target absolute error, singular-endpoint handling, thread count, and seed.
- Public methods include `integrate()`, `cancel()`, `variance()`, `current_error_estimate()`, `estimated_time_to_completion()`, `update_target_error()`, `progress()`, `current_estimate()`, and `calls()`.
- Internal per-thread arrays store call counts, running variance accumulators, and running averages.

## Control Flow

The constructor validates bounds, classifies each dimension, adjusts endpoints for singular sampling when requested, computes finite-domain volume, wraps the user integrand with coordinate transforms and Jacobian factors, and seeds one initial sample per thread. `integrate()` launches `m_integrate` asynchronously. The master loop starts worker threads, polls every 100 ms, merges per-thread averages and variance sums, and stops after at least 2048 calls and once the target error is reached. Workers repeatedly generate uniform random coordinates, transform/evaluate the integrand, reject non-finite results through policy errors, and update running mean/variance with Kahan-compensated Welford-style updates.

## Dependencies

The header uses the C++ standard threading, futures, atomics, random, chrono, functional, vector, map, type-traits, and stream facilities. Boost dependencies are policy error handling and floating-point classification.

## Integration Points

The integrator is stateful and asynchronous: callers receive a `std::future<Real>` from `integrate()` while progress methods read atomics. The random-number generator type is a template parameter, enabling deterministic tests or custom generators. Policy error handling is used for invalid bounds and non-finite integrand outputs. Infinite-domain integration depends on the coordinate transforms embedded in the constructor lambda.

## Risks

The header itself notes that `current_error_estimate()` can read variance and total calls out of sync. The constructor allocates atomic arrays using the original `threads` parameter after clamping `m_num_threads`, so `threads == 0` is a sensitive case. The integrand is captured by reference in the stored lambda, so the original callable must outlive the integrator. Monte Carlo convergence is slow and probabilistic, and infinite-domain transforms can produce high-variance estimates for heavy-tailed functions. Cancellation mutates the seed and forces the error goal to max, which affects restart behavior.

## Test/Build Signals

Useful tests include deterministic runs with a fixed seed and simple known integrals, validation of invalid-bound and non-finite-integrand policy paths, thread-count edge cases, cancellation/restart behavior, and progress/error monotonic sanity checks. Build signals should include thread-enabled linking and compilers that support atomic operations for the chosen `Real`.
