# Research: sources/llvm-project/third-party/boost-math/include/boost/math/distributions/beta.hpp

## Purpose
This header implements the beta distribution over `[0, 1]` with positive shape parameters `alpha` and `beta`. It delegates core numerical work to Boost.Math incomplete beta functions and exposes parameter estimators.

## Important APIs/Data Structures
- `beta_distribution<RealType, Policy>` stores `m_alpha` and `m_beta`.
- Static estimators include `find_alpha(mean, variance)`, `find_beta(mean, variance)`, and inverse-CDF based overloads that solve one shape parameter from the other.
- `beta_detail` validates alpha, beta, probability, x, mean, and variance.
- Free accessors include `range`, `support`, `mean`, `variance`, `mode`, skewness/kurtosis, `pdf`, `cdf`, complement CDF, quantile, and complement quantile.

## Control Flow
Construction validates positive finite shape parameters. `pdf` handles endpoint corner cases before calling `ibeta_derivative`; endpoint singularities raise overflow according to policy. `cdf` and complement call `ibeta` and `ibetac`, avoiding cancellation. Quantiles call `ibeta_inv` and `ibetac_inv` with explicit probability validation.

## Dependencies
The header depends on Boost special beta functions, root tools, complement wrappers, common error handling, floating-point classification, and policies. It intentionally does not typedef `beta_distribution<double>` as `beta` to avoid clashing with the beta special function.

## Integration Points
The distribution is a core dependency for binomial-style computations elsewhere in Boost.Math. It includes `detail/derived_accessors.hpp` after all distribution-specific overloads so generic median and derived measures can resolve correctly.

## Risks
Endpoint behavior is subtle for shape parameters less than or equal to one. Mode is undefined unless both shape parameters exceed one. The mean/variance parameter estimators only check positivity, so variance values incompatible with the supplied mean can produce invalid shape results unless callers validate the model.

## Test/Build Signals
Tests should cover uniform beta `(1,1)`, asymmetric shapes, endpoint PDF cases, complement accuracy in tails, quantile round trips, mode domain errors, and all static parameter-estimation helpers.
