# Research: sources/llvm-project/third-party/boost-math/include/boost/math/distributions/arcsine.hpp

## Purpose
This header implements the generalized arcsine distribution over a finite interval `[x_min, x_max]`. It provides construction, parameter access, common statistics, density, CDF, complemented CDF, quantile, and complemented quantile.

## Important APIs/Data Structures
- `arcsine_distribution<RealType, Policy>` stores `m_x_min` and `m_x_max`.
- `arcsine` is a `double` typedef.
- `arcsine_detail` contains validation helpers for endpoints, probabilities, and random variates.
- Free functions implement `range`, `support`, `mean`, `variance`, `mode`, `median`, `skewness`, `kurtosis`, `pdf`, `cdf`, and `quantile`.

## Control Flow
Construction validates finite endpoints and `x_min < x_max`. Distribution methods repeat validation through local helpers, then apply closed-form formulas. `pdf` evaluates `1 / (pi * sqrt((x - lo) * (hi - x)))`. `cdf` uses `asin`, while the complement uses `acos` for better tail accuracy. Quantiles use squared sine or cosine expressions depending on whether the probability is direct or complemented.

## Dependencies
The file depends on Boost configuration, tuple and promotion helpers, `complement.hpp`, `detail/common_error_handling.hpp`, constants, floating-point classification, and Boost policy error handling. Non-NVRTC builds also include forward declarations, `<cmath>`, `<utility>`, and `<exception>`.

## Integration Points
It supports Boost.Math's complement wrapper through `complement(dist, x)` overloads and includes `detail/derived_accessors.hpp` at the end for generic derived properties. It uses policy-driven domain errors and GPU annotation macros on the public functions.

## Risks
The density is singular at both endpoints even though endpoint values pass validation; this can produce infinities through the formula. `mode` is intentionally undefined because there are two modes and raises a domain error. The special cases in quantile currently return `0` or `1`, which match the standard interval but require scrutiny for generalized endpoints.

## Test/Build Signals
Tests should cover default and custom intervals, invalid endpoint validation, endpoint CDF/quantile behavior, complement accuracy near tails, and policy behavior for undefined mode and invalid probabilities. Build checks should include two-phase lookup with the final `derived_accessors.hpp` include.
