# Research: sources/llvm-project/third-party/boost-math/include/boost/math/special_functions/gamma.hpp

## Purpose
This is the central Boost.Math gamma-function header. It implements complete gamma, log gamma, `tgamma1pm1`, lower and upper incomplete gamma, regularized `gamma_p`/`gamma_q`, gamma ratios, and the derivative of regularized lower gamma.

## Important APIs/Data Structures
- Public APIs: `tgamma`, `lgamma`, `tgamma1pm1`, `tgamma_lower`, `gamma_p`, `gamma_q`, `tgamma_delta_ratio`, `tgamma_ratio`, and `gamma_p_derivative`.
- Core internals include `gamma_imp`, `lgamma_imp`, `lower_gamma_series`, `upper_gamma_fraction`, `regularised_gamma_prefix`, `full_igamma_prefix`, `gamma_incomplete_imp`, and `gamma_incomplete_imp_final`.
- Ratio helpers include `tgamma_delta_ratio_imp_lanczos`, `tgamma_delta_ratio_imp`, and `tgamma_ratio_imp`.
- Dispatch uses Boost policies, Lanczos traits, precision tags, and GPU/NVRTC conditional paths.

## Control Flow
Complete gamma and log gamma dispatch through Lanczos evaluation when available, reflection for negative arguments, factorial shortcuts for small integers, and Bernoulli/Stirling-style fallback when Lanczos is undefined. Incomplete gamma first validates `a > 0` and `x >= 0`, then selects an evaluation method: finite sums for integer and half-integer `a`, lower series for `P`, upper continued fractions for `Q`, small-`x` approximations, Temme asymptotics near the transition region, or large-`x` expansions. The `invert` and `normalised` flags unify four public incomplete-gamma variants in one implementation. Ratio functions choose factorial lookup, finite products, direct gamma division, Lanczos ratios, logarithmic fallbacks, or Bernoulli fallback depending on size and sign.

## Dependencies
The header depends on Boost series and fraction tools, precision and promotion tools, policy error handling, constants, `log1p`, `powm1`, `sqrt1pm1`, Lanczos support, `fpclassify`, unchecked factorials, lgamma small helpers, Bernoulli, polygamma, incomplete-gamma large asymptotics, inverse gamma details, and `erf`.

## Integration Points
This file is a dependency hub for many Boost.Math distributions and special functions. Hypergeometric regularization uses `lgamma`; incomplete gamma inverse headers are included at the end; policy normalization controls promotion, precision, error behavior, and iteration limits.

## Risks
The implementation has many region switches, each with numerical boundary risk. Reflection near negative integers can lose precision or raise poles. Large non-normalized incomplete gamma may overflow unless log paths trigger. GPU paths bypass some host-side recursion and exception handling. Policy or Lanczos changes can alter many downstream functions.

## Test/Build Signals
Tests should cover complete gamma poles, small arguments, negative non-integers, large values, log-gamma sign output, all four incomplete-gamma variants, derivatives at `x = 0`, ratio edge cases, policy-driven domain/overflow behavior, and high-precision builds. Regression tests around method-switch thresholds are especially important.
