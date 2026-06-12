# Research: sources/llvm-project/third-party/boost-math/include/boost/math/special_functions/hypergeometric_0F1.hpp

## Purpose
This header implements the confluent hypergeometric limit function `0F1(b; z)` with series, continued-fraction, and Bessel-relation evaluation paths.

## Important APIs/Data Structures
- `detail::hypergeometric_0F1_cf<T>` is a continued-fraction term generator.
- `detail::hypergeometric_0F1_cf_imp` evaluates that continued fraction with policy iteration limits.
- `detail::hypergeometric_0F1_imp` selects the algorithm.
- Public APIs: `hypergeometric_0F1(b, z, policy)` and default-policy overload.

## Control Flow
The implementation returns `1` for `z == 0` and raises a pole error when `b` is a nonpositive integer. For negative enough `z` with moderate `b`, it avoids the generic Taylor series: if `abs(z / b) > 4`, it uses the Bessel relation; otherwise it uses the continued fraction. All other cases use `detail::hypergeometric_0F1_generic_series`.

## Dependencies
The header depends on Boost policy support, policy error handling, `detail/hypergeometric_series.hpp`, and `detail/hypergeometric_0F1_bessel.hpp`.

## Integration Points
The public wrapper follows Boost.Math promotion, policy normalization, FPU exception guard, and checked narrowing. It shares generic hypergeometric series infrastructure with other hypergeometric headers.

## Risks
Algorithm thresholds are heuristic and tuned for cancellation/divergence behavior. The Bessel relation is chosen for accuracy in alternating regions but imports Bessel-function failure modes. Continued-fraction convergence depends on policy iteration limits.

## Test/Build Signals
Tests should cover `z == 0`, pole errors for `b = 0, -1, ...`, negative `z` across the `-5` and `abs(z / b) > 4` thresholds, policy iteration failures, and comparisons to known Bessel identities.
