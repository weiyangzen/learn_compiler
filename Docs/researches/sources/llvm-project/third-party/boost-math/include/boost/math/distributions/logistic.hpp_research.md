# Research: sources/llvm-project/third-party/boost-math/include/boost/math/distributions/logistic.hpp

## Purpose

This header implements Boost.Math's logistic distribution template and its standard distribution operations. It supports location and scale parameters, policy-driven error handling, direct and complemented CDF/quantile APIs, and distribution statistics.

## Important APIs and Data Structures

- `logistic_distribution<RealType, Policy>` stores `m_location` and `m_scale`, exposes `location()` and `scale()`, and defines `value_type` and `policy_type`.
- `logistic` is a `logistic_distribution<double>` alias.
- Deduction guides promote constructor argument types through `boost::math::tools::promote_args`.
- Distribution functions include `range`, `support`, `pdf`, `cdf`, `logcdf`, `quantile`, complement overloads for `cdf`, `logcdf`, `quantile`, and statistics functions.
- Statistics APIs include `mean`, `variance`, `mode`, `median`, `skewness`, `kurtosis_excess`, `kurtosis`, and `entropy`.

## Control Flow

The constructor stores the provided parameters, then validates scale and location using `detail::check_scale` and `detail::check_location`. The free functions independently retrieve scale and location, validate both through common error handling, then validate `x` or probability arguments as needed.

`pdf()` handles infinities as zero density, validates `x`, computes `(location - x) / scale`, and guards overflow by comparing against `tools::log_max_value<RealType>()`. It then evaluates the logistic density in terms of `exp(power)`, with an additional branch intended to avoid overflow in the denominator for large exponent values.

`cdf()` computes `1 / (1 + exp((location - x) / scale))`, returning exact 0 or 1 when the exponent would overflow beyond the representable range. `logcdf()` follows the same validation and overflow guards, then returns `-log1p(exp(power))`. `quantile()` validates the probability, raises overflow for exact endpoints, and computes `location - scale * log((1 - p) / p)`.

Complemented CDF and log-CDF overloads switch to `(x - location) / scale` and return the upper-tail probability or its logarithmic form. The complemented quantile computes `location + scale * log((1 - q) / q)`, with endpoint overflow handling reversed for upper-tail probability.

## Dependencies

The header depends on Boost.Math configuration, numeric limits, tuple/pair support, precision helpers, distribution forward declarations, common distribution error handling, complement support, `log1p`, constants, and policy/error handling headers. It also includes `detail/derived_accessors.hpp` at the end after defining distribution accessors.

The implementation uses `BOOST_MATH_GPU_ENABLED`, `BOOST_MATH_STD_USING`, `tools::log_max_value`, `tools::max_value`, `boost::math::numeric_limits`, `boost::math::constants::pi`, and policy-based overflow/domain validation.

## Integration Points

The file participates in Boost.Math's generic distribution interface through overloads of free functions rather than member functions. It integrates with `complement(dist, value)` by accepting `complemented2_type<logistic_distribution<RealType, Policy>, RealType>`. It also integrates with derived accessors by including the derived accessor header only after base accessors and summary statistics are available.

The policy template argument is threaded through validation and overflow handling, making the distribution behavior configurable for users that customize Boost.Math policies.

## Risks

`logcdf()` special handling for infinities and exponent overflow returns `0` or `1` in several branches even though logarithmic CDFs usually have limits of `-inf` or `0`. The same pattern appears in complemented `logcdf()`. These branches need targeted tests because they may expose inconsistent log-probability semantics at tails.

The `pdf()` overflow-avoidance condition is nontrivial and should be tested for large positive and negative `(location - x) / scale` values. It attempts to avoid denominator overflow, but the algebra and comparisons are delicate for unusual `RealType` ranges or very large scale values.

Endpoint quantiles intentionally raise overflow for exact 0 and 1. Test expectations must follow the active policy because policies can convert these into exceptions, infinities, or other configured behavior.

## Test and Build Signals

Tests should verify `cdf(quantile(p))` and `quantile(cdf(x))` over representative probabilities and locations/scales, complement identities, endpoint behavior, infinities, and `logcdf` versus `log(cdf)` for non-underflowing values. Statistical functions should be checked for the known mean/location, variance `pi^2 scale^2 / 3`, zero skewness, and kurtosis excess `6/5`.

Build signals include successful standalone inclusion, template instantiation for `float`, `double`, and extended precision types, policy customization, and use of generic Boost.Math functions plus `complement()` overloads without ambiguity.
