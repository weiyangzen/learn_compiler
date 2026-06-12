# Research: sources/llvm-project/third-party/boost-math/include/boost/math/distributions/rayleigh.hpp

## Purpose

This header implements Boost.Math's Rayleigh distribution. It provides the scale-only distribution type, PDF/log-PDF, CDF/log-CDF, complements, quantiles, moments, entropy, and validation for the non-negative random variable domain.

## Important APIs/Data Structures

- `boost::math::rayleigh_distribution<RealType, Policy>` stores scale `m_sigma` and exposes `sigma()`.
- `boost::math::rayleigh` aliases the double specialization.
- Detail validation helpers are `verify_sigma` and `verify_rayleigh_x`.
- Free functions implement `range`, `support`, `pdf`, `logpdf`, `cdf`, `logcdf`, `quantile`, complemented `cdf`, complemented `logcdf`, complemented `quantile`, `mean`, `variance`, `mode`, `median`, `skewness`, `kurtosis`, `kurtosis_excess`, and `entropy`.

## Control Flow

Construction validates finite positive sigma. `pdf` and `logpdf` validate sigma and non-negative non-NaN `x`, return zero or negative infinity for infinite `x`, and compute the Rayleigh density formula. `cdf` uses `-expm1(-x^2 / (2 sigma^2))` for improved accuracy near zero, while `logcdf` uses `log1p`.

Regular quantile validates probability, returns zero for `p == 0`, raises overflow for `p == 1`, and computes `sqrt(-2 sigma^2 log1p(-p))`. Complemented CDF directly returns `exp(-x^2 / (2 sigma^2))`, with a guard for very large exponent arguments, and complemented quantile computes `sqrt(-2 sigma^2 log(q))` with endpoint handling. Moments and shape statistics are closed-form constants or simple scale formulas.

## Dependencies

The header includes Boost.Math config, integer and tuple utilities, numeric limits, distribution forward declarations, constants, `log1p`, `expm1`, `complement.hpp`, and common error handling. It also includes `detail/derived_accessors.hpp` after defining distribution-specific accessors.

## Integration Points

The type participates in Boost.Math's standard distribution API and complement protocol. It relies on shared constants such as `root_half_pi`, `four_minus_pi`, `root_ln_four`, `one_div_root_two`, and Euler's constant. Derived accessors can build additional distribution functions once these primitives are defined.

## Risks

Domain handling permits positive infinity through `verify_rayleigh_x` but rejects NaN and negative values; each public function then needs its own infinity behavior. `logpdf` at `x == 0` naturally produces negative infinity through `log(0)`, so tests should not mistake that for a validation failure. Complemented log-CDF returns zero when the exponent argument exceeds max value, matching `log(1)` style behavior after underflow safeguards. Quantiles at endpoint probabilities use overflow signaling and should remain policy-consistent.

## Test/Build Signals

Tests should cover sigma validation, `x == 0`, positive finite `x`, infinite `x`, regular and complemented CDF/log-CDF consistency, quantile round trips, endpoint probabilities, moment formulas, and entropy. Header-only build coverage should instantiate default and custom policy forms and use `derived_accessors.hpp` consumers.
