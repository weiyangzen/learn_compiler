# Research: sources/llvm-project/third-party/boost-math/include/boost/math/distributions/normal.hpp

## Purpose

This header implements Boost.Math's normal distribution. It provides a compact distribution class for mean and standard deviation, probability and log-probability functions, CDF/complement/quantile functions based on error functions, and standard moment/accessor functions.

## Important APIs/Data Structures

- `boost::math::normal_distribution<RealType, Policy>` stores `m_mean` and `m_sd`.
- `boost::math::normal` aliases `normal_distribution<double>`.
- Accessors include `mean()`, `standard_deviation()`, `location()`, and `scale()`.
- Free functions implement `range`, `support`, `pdf`, `logpdf`, `cdf`, `quantile`, complemented `cdf`, complemented `quantile`, `mean`, `standard_deviation`, `mode`, `median`, `skewness`, `kurtosis`, `kurtosis_excess`, and `entropy`.

## Control Flow

Construction validates scale and location using common distribution error handling. `range` and `support` return negative to positive infinity when available, otherwise finite max bounds. `pdf` and `logpdf` validate scale, location, and `x`, special-case infinite `x`, and compute the Gaussian density or its logarithm directly.

`cdf` validates inputs, maps infinities to exact probabilities, computes `(x - mean) / (sd * sqrt(2))`, and returns `erfc(-diff) / 2`. The complemented CDF uses `erfc(diff) / 2` to avoid lower-tail subtraction. Quantile validates probability and uses `erfc_inv(2 * p)` or the complemented equivalent, then rescales by `sd * sqrt(2)` and shifts by `mean`.

## Dependencies

The header includes Boost.Math configuration, tuple and numeric-limit utilities, promotion helpers, distribution forward declarations, `erf.hpp`, `complement.hpp`, common error handling, constants, and policy definitions. It finishes with `detail/derived_accessors.hpp`.

## Integration Points

The normal distribution is a common fallback and approximation target for other headers, including non-central t and non-central beta quantile approximations. Its `location()` and `scale()` synonyms allow generic location/scale helpers to treat it uniformly. It also exposes complement overloads expected by Boost.Math's generic distribution interface.

## Risks

Accuracy depends on `erfc` and `erfc_inv`, especially in extreme tails. Endpoint probabilities passed to `quantile` rely on `check_probability` and special-function behavior, so policy changes can alter overflow or domain handling. Scale validation must reject non-positive standard deviations consistently across constructor and function calls. Entropy uses `2*pi*e*sd^2`, which can overflow for very large scales.

## Test/Build Signals

Tests should cover standard normal values, shifted/scaled values, infinities in CDF/PDF, complemented tails, quantile-CDF round trips, invalid scale handling, and entropy. This header is template-only and should be built through normal distribution users and downstream non-central distributions that rely on normal approximations.
