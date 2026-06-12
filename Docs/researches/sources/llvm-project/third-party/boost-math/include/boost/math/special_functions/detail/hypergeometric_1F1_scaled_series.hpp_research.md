# Research: sources/llvm-project/third-party/boost-math/include/boost/math/special_functions/detail/hypergeometric_1F1_scaled_series.hpp

## Purpose
This header evaluates the `1F1` defining series while returning a result scaled by `exp(-z)`. It is designed for cases where the unscaled series or final exponential would overflow.

## Important APIs/Data Structures
The single API is `hypergeometric_1F1_scaled_series<T, Policy>(a,b,z,pol,function)`. Local state includes `sum`, `term`, `current_scaling`, and a negative `log_scaling_factor` used to keep intermediate values below `sqrt(max_value<T>())`.

## Control Flow
The function sums the ordinary `1F1` series term by term. Whenever `sum` grows beyond the upper threshold, both `sum` and `term` are multiplied by an exponential scaling factor and `current_scaling` records the logarithmic adjustment. After convergence by relative term size, it computes `-z - current_scaling`, applies additional scaling in chunks if necessary, and returns `sum * exp(adjusted_z)`.

## Dependencies
It includes `<array>` and `<cstdint>` but primarily depends on Boost.Math policy and tools functions available through the including context: epsilon, max series iterations, error handling, `lltrunc`, `log_max_value`, and standard math.

## Integration Points
This is a helper for `1F1` paths that need an exponentially scaled answer. It uses a diagnostic function name supplied by the caller for policy errors.

## Risks
The code assumes positive growth checks based on `sum >= upper_limit`; signed or oscillatory sums can still produce large-magnitude intermediate values without triggering that exact condition. Denominator poles are not guarded here, so callers must validate `b`. The final loop chunks `z` relative to the scaling factor and depends on correct sign accounting.

## Test/Build Signals
Tests should compare `scaled_series * exp(z)` to unscaled references where finite, and compare scaled values directly for large positive `z`. Include denominator-near-pole caller tests, oscillatory negative `z`, and policy max-iteration failure cases.
