# Research: sources/llvm-project/third-party/boost-math/include/boost/math/distributions/students_t.hpp

## Purpose

This header implements Boost.Math's Student's t distribution. It provides a templated `students_t_distribution<RealType, Policy>` parameterized by degrees of freedom and supports density, distribution, quantile, complement, moment, entropy, and parameter-estimation APIs.

## Important APIs and Data Structures

- `students_t_distribution<RealType, Policy>` stores one data member, `df_`, representing degrees of freedom.
- `students_t` is the `double` convenience typedef.
- `degrees_of_freedom()` exposes the parameter.
- `find_degrees_of_freedom(difference_from_mean, alpha, beta, sd, hint)` estimates degrees of freedom for sample-size style calculations.
- Distribution APIs include `range`, `support`, `pdf`, `cdf`, `quantile`, complemented `cdf`, complemented `quantile`, `mode`, `median`, `mean`, `variance`, `skewness`, `kurtosis`, `kurtosis_excess`, and `entropy`.
- `detail::sample_size_func` is the root-finding functor used by `find_degrees_of_freedom`.

## Control Flow

Construction validates that degrees of freedom are greater than zero or positive infinity. The `pdf` function validates non-NaN `x` and valid degrees of freedom, returns zero for infinite `x`, and switches to the standard normal PDF when `df > 1 / epsilon` according to policy precision. Otherwise it evaluates the t-density using either `log1p` for small `x*x/df` or `pow` for the general case, normalized by `sqrt(df) * beta(df/2, 1/2)`.

The `cdf` function validates degrees of freedom and `x`, returns exact results for `x == 0` and infinities, and uses the standard normal CDF for very large degrees of freedom. For normal finite `df`, it evaluates the incomplete beta expression and selects between `ibetac(1/2, df/2, z)` and `ibeta(df/2, 1/2, z)` to reduce rounding error depending on the relative size of `df` and `x*x`.

The direct `quantile` validates degrees of freedom and probability, returns signed overflow errors for probabilities 0 and 1, returns zero for probability 0.5, and otherwise delegates to `detail::fast_students_t_quantile`. Complemented CDF and quantile exploit symmetry by calling `cdf(dist, -x)` and negating the direct quantile.

`find_degrees_of_freedom` builds a `sample_size_func`, brackets and solves a root from the hint, and returns the midpoint of the final bracket or raises an evaluation error on iteration exhaustion. Moment functions enforce the known existence constraints: mean requires `df > 1`, variance requires `df > 2`, skewness requires `df > 3`, and kurtosis requires `df > 4`.

## Dependencies

The file depends on Boost.Math config, tuples/pairs, integer types, numeric limits, forward declarations, beta and incomplete beta functions, digamma, complement wrappers, common error handling, the normal distribution, and policies. It also depends on Boost.Math root-solving utilities indirectly through the parameter-estimation implementation.

## Integration Points

The distribution is exposed through the standard Boost.Math free-function interface and supports complement wrappers. It integrates with `normal_distribution` as an asymptotic approximation for very large degrees of freedom, with `ibeta`/`ibetac` for CDF evaluation, with `fast_students_t_quantile` for inverse CDF computation, and with `derived_accessors.hpp` at the end of the file for generic accessor support. Policy settings control precision thresholds, error behavior, and root-iteration limits.

## Risks

The distribution has several mathematically undefined moments; generic code must not assume all moment APIs are valid for all positive degrees of freedom. Very large finite degrees of freedom are intentionally approximated by the normal distribution based on policy epsilon, so precision policy changes can alter control flow. The `find_degrees_of_freedom` probability validation uses a combined boolean expression that should be reviewed carefully if changed, because both `alpha` and `beta` must be valid probabilities for the root problem to be meaningful. Extreme quantiles may raise overflow or evaluation errors under policy control.

## Test/Build Signals

Tests should cover exact central cases (`cdf(0) == 0.5`, `quantile(0.5) == 0`, zero mode/median), infinity handling, complement symmetry, normal-approximation behavior for huge or infinite degrees of freedom, and round-trips between CDF and quantile. Moment tests should verify both valid results and domain errors at the threshold degrees of freedom. Parameter-estimation tests should exercise root convergence and policy iteration failure behavior.
