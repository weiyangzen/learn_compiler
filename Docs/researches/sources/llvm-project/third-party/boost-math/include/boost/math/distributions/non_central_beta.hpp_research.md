# Research: sources/llvm-project/third-party/boost-math/include/boost/math/distributions/non_central_beta.hpp

## Purpose

This header implements Boost.Math's non-central beta distribution. It provides the public distribution type and the numerical machinery for density, CDF, complement, quantile, mode, mean, and variance. The implementation is built around Poisson-weighted beta terms, root finding on the interval `[0, 1]`, and careful choice of lower-tail versus upper-tail computations.

## Important APIs/Data Structures

- `boost::math::non_central_beta_distribution<RealType, Policy>` stores alpha `a`, beta `b`, and non-centrality parameter `ncp`.
- `boost::math::non_central_beta` aliases the double specialization.
- Detail algorithms include `non_central_beta_p`, `non_central_beta_q`, `non_central_beta_cdf`, `non_central_beta_pdf`, `nc_beta_pdf`, `nc_beta_quantile`, `bracket_and_solve_root_01`, `hypergeometric_2F2`, and the `nc_beta_quantile_functor`.
- Free functions implement `range`, `support`, `mode`, `mean`, `variance`, undefined `skewness` and `kurtosis_excess` stubs, `kurtosis`, `pdf`, `cdf`, complemented `cdf`, `quantile`, and complemented `quantile`.

## Control Flow

Construction validates `alpha`, `beta`, and non-centrality through beta and common distribution checks. `cdf` and complemented `cdf` validate parameters and `x`, use the central beta distribution when non-centrality is zero, and otherwise call `detail::non_central_beta_cdf(x, 1 - x, a, b, lambda, invert, Policy())`.

`non_central_beta_cdf` handles exact boundaries, computes an approximate crossing point from `a`, `b`, and `lambda`, then chooses `non_central_beta_q` when the complement is expected to be smaller or `non_central_beta_p` otherwise. The implementation passes both `x` and `1 - x` to avoid loss of accuracy near one. `pdf` starts near the peak of the Poisson weight, performs stable backward recursion and forward recursion over beta-derivative terms, and raises an evaluation error if the series exceeds the policy iteration limit. Quantile uses the mean approximation as an initial guess, brackets within `[0, 1]`, and refines with TOMS 748.

## Dependencies

The header depends on Boost.Math configuration, tuple and integer helpers, `numeric_limits`, distribution forward declarations, beta special functions, `complement.hpp`, the central `beta_distribution`, `detail/generic_mode.hpp`, common error handling, `fpclassify`, `trunc`, root tools, series tools, and policy error handling. It also uses `detail/derived_accessors.hpp` after defining accessors.

## Integration Points

The non-central F distribution transforms its variable to a non-central beta distribution and calls this header's CDF, PDF, and quantile logic. The implementation also integrates with Boost.Math's `complement` protocol, policy normalization, checked narrowing casts, and generic mode-finding infrastructure. Public undefined-moment functions deliberately trigger policy/static assertion paths rather than silently returning formulas that are not implemented.

## Risks

The CDF and PDF are series-based and can fail to converge under policy iteration limits in difficult tails or large non-centrality cases. The mean and variance rely on `hypergeometric_2F2`; the variance comment notes that relative error can be arbitrarily large even when absolute error is small. `skewness` and `kurtosis_excess` are intentionally unavailable, so generic callers expecting all distribution moments may hit compile-time or evaluation errors. Quantile root bracketing is constrained to `[0, 1]`; changes to the initial guess or crossing logic can cause hard-to-debug tail failures.

## Test/Build Signals

Validation should compile the header through public distribution APIs and through non-central F, which is an important downstream consumer. Numerical tests should cover central fallback with `lambda == 0`, `x == 0`, `x == 1`, lower and upper tail CDFs, PDF convergence, quantiles near 0 and 1, and policy behavior for undefined moments and iteration-limit failures.
