# Research: sources/llvm-project/third-party/boost-math/include/boost/math/distributions/exponential.hpp

## Purpose
This header implements the exponential distribution parameterized by positive rate `lambda`. It provides density, log-density, CDF, log-CDF, quantiles, upper-tail complements, moments, and entropy.

## Important APIs/Data Structures
The primary type is `exponential_distribution<RealType = double, Policy = policies::policy<> >` with `lambda()`. The alias `exponential` selects double. Validation helpers in `detail` are `verify_lambda` and `verify_exp_x`.

Public free functions include `range`, `support`, `pdf`, `logpdf`, `cdf`, `logcdf`, `quantile`, complement `cdf`, complement `logcdf`, complement `quantile`, `mean`, `standard_deviation`, `mode`, `median`, `skewness`, `kurtosis`, `kurtosis_excess`, and `entropy`.

## Control Flow
Construction validates positive finite `lambda`. Variate validation rejects negative values and NaN while allowing infinity in paths that handle it. `pdf` returns zero for infinite `x`, otherwise `lambda * exp(-lambda*x)`. `logpdf` computes `log(lambda) - lambda*x`.

`cdf` uses `-expm1(-lambda*x)` for accuracy near zero. `logcdf` uses `log1p(-exp(-lambda*x))`. Complement CDF returns `exp(-lambda*x)` and complement log-CDF returns `-lambda*x`, with max-value handling. Quantile functions validate probabilities and use `-log1p(-p)/lambda` or `-log(q)/lambda`, raising overflow at infinite quantile endpoints.

## Dependencies
The header depends on Boost.Math config, tuple and numeric limits, constants, `log1p`, `expm1`, complement wrappers, common error handling, policies, and standard math functions. It includes `derived_accessors.hpp` at the end.

## Integration Points
The distribution follows Boost.Math’s free-function API and participates in complement dispatch for upper-tail accuracy. It defines `standard_deviation` directly, so generic `variance` from `derived_accessors.hpp` can square it if no explicit variance overload is present.

## Risks
The parameter is a rate despite one error string calling it a scale parameter. `support` starts at `min_value<RealType>()` rather than zero to avoid a discontinuity, while `range` starts at zero; callers should understand that distinction. Log-CDF near very large `x` can approach `log(1)` and lose sensitivity, while complement log-CDF remains simple and stable.

## Test/Build Signals
Tests should cover lambda validation, negative and infinite variates, CDF/log-CDF accuracy near zero, complement tail accuracy for large `x`, quantile endpoint overflow, and derived variance behavior. Build signals include MSVC warning suppression and final derived accessor inclusion.
