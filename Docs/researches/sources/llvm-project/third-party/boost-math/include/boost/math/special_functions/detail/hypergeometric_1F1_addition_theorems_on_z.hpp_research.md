# Research: sources/llvm-project/third-party/boost-math/include/boost/math/special_functions/detail/hypergeometric_1F1_addition_theorems_on_z.hpp

## Purpose
This header implements addition-theorem based evaluation of `1F1(a,b,z+k)`, mainly for shifting the argument `z` while recurring in parameters. Most variants are archived under `#if 0`; the active path is a backward-on-`a`/unchanged-`b` addition theorem.

## Important APIs/Data Structures
The active term generator is `hypergeometric_1f1_recurrence_on_z_minus_zero_series<T, Policy>`. The active wrapper is `hypergeometric_1f1_recurrence_on_z_minus_zero(a,b,z,k,pol,log_scaling)`. Inactive but documented series cover plus/plus, zero/minus, plus/zero, zero/plus, and minus/minus recurrence directions.

## Control Flow
The active series seeds two adjacent `1F1` values, `M(a,b,z)` and `M(a-1,b,z)`, through `hypergeometric_1F1_imp`. It aligns their log scaling, optionally rescales large seeds, and then yields terms combining an addition-theorem coefficient with successive backward recurrence values in `a`. The wrapper sums with `tools::sum_series`, adds the series scale to `log_scaling`, checks policy iteration limits, and applies the final `exp(k) * pow(z/(z+k), b-a)` factor.

## Dependencies
The file includes `boost/math/tools/series.hpp` and relies on forward-visible `hypergeometric_1F1_imp`, policy epsilon/iteration helpers, `BOOST_MATH_ASSERT`, and standard math functions.

## Integration Points
This helper integrates with `1F1` dispatch when shifting `z` is preferable to direct evaluation. It updates a caller-owned `long long log_scaling`, matching the scaling convention used by the surrounding hypergeometric internals.

## Risks
The comments note poor and wave-like convergence for some negative-`a` cases. Preconditions such as `(z + k) / z > 0.5` are asserted rather than fully enforced. Because the series calls back into `hypergeometric_1F1_imp`, incorrect dispatch can create recursive instability or expensive nested evaluation.

## Test/Build Signals
Tests should compare shifted results against direct `hypergeometric_1F1_imp(a,b,z+k)` for positive and negative `k`, especially near the asserted domain boundary. Build signals include ensuring inactive code remains excluded and active templates instantiate with multiprecision types and policy-scaled results.
