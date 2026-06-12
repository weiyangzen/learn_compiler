# Research: sources/llvm-project/third-party/boost-math/include/boost/math/distributions/non_central_f.hpp

## Purpose

This header implements Boost.Math's non-central F distribution. Rather than maintaining independent CDF and quantile algorithms, it transforms the F variate into a non-central beta variate and reuses `non_central_beta_distribution` for probability and inverse calculations. It also supplies closed-form moments where they are defined.

## Important APIs/Data Structures

- `boost::math::non_central_f_distribution<RealType, Policy>` stores numerator degrees of freedom `v1`, denominator degrees of freedom `v2`, and non-centrality `ncp`.
- `boost::math::non_central_f` aliases the double specialization.
- Accessors are `degrees_of_freedom1()`, `degrees_of_freedom2()`, and `non_centrality()`.
- Free functions provide `range`, `support`, `mean`, `mode`, `variance`, `skewness`, `kurtosis_excess`, `kurtosis`, `pdf`, `cdf`, complemented `cdf`, `quantile`, and complemented `quantile`.

## Control Flow

Construction validates both degrees of freedom and non-centrality. Moment functions validate inputs and enforce denominator-degree thresholds: mean requires `v2 > 2`, variance requires `v2 > 4`, skewness requires `v2 > 6`, and kurtosis excess requires `v2 > 8`.

`pdf` maps `x` to `y = x * (v1 / 2) / (v2 / 2)`, evaluates the non-central beta PDF at `y / (1 + y)`, and applies the Jacobian factor. `cdf` and complemented `cdf` validate `x` as finite and non-negative, compute `alpha = v1 / 2`, `beta = v2 / 2`, transform to `c = y / (1 + y)` and `1 - c = 1 / (1 + y)`, then call `detail::non_central_beta_cdf` with both values for accuracy near one. Quantiles invert the non-central beta distribution and transform `x / (1 - x)` back to the F scale, signaling overflow when the beta quantile is exactly one.

## Dependencies

The header includes Boost.Math config, tuple utilities, promotion helpers, `non_central_beta.hpp`, `detail/generic_mode.hpp`, `special_functions/pow.hpp`, and policy definitions. Its distribution-specific accessors are followed by `detail/derived_accessors.hpp`.

## Integration Points

This distribution is tightly integrated with `non_central_beta.hpp`; most CDF, PDF, and quantile behavior depends on that header's series and root-finding logic. It also participates in Boost.Math's `complement` convention and generic distribution free-function interface. Generic mode finding is used with a mean-like starting guess when available.

## Risks

Accuracy and convergence risks are inherited from non-central beta calculations, especially in tails and near transformed beta value one. Domain thresholds for moments are important because formulas are undefined below specific denominator degrees of freedom. The public CDF treats non-finite `x` as a domain error, so callers expecting infinity to map to probability one may be surprised. Quantile overflow is possible for upper-tail probabilities that map to an unrepresentable F variate.

## Test/Build Signals

Tests should cover constructor validation, moment-domain cutoffs, central and non-central parameter sets, CDF/complement consistency, PDF transformation against non-central beta, quantile round trips, and overflow handling when transformed beta quantiles approach one. Build signals come from template instantiation through standard Boost.Math distribution calls and derived accessors.
