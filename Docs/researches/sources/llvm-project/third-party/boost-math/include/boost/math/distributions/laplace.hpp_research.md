# Research: sources/llvm-project/third-party/boost-math/include/boost/math/distributions/laplace.hpp

## Purpose

This header implements Boost.Math's Laplace distribution template, including construction, density, log-density, cumulative probability, log-cumulative probability, quantiles, complement overloads, and common distribution statistics. The distribution is parameterized by a location and a positive scale and is exposed as `boost::math::laplace_distribution<RealType, Policy>` plus the `double` alias `boost::math::laplace`.

## Important APIs and Data Structures

- `laplace_distribution<RealType, Policy>` stores `m_location` and `m_scale`, exposes `location()`, `scale()`, and `check_parameters()`, and declares `value_type` and `policy_type`.
- Deduction guides promote constructor argument types through `boost::math::tools::promote_args`.
- `range()` and `support()` return the full real line, using infinities when available and `tools::max_value` otherwise.
- Probability APIs include `pdf`, `logpdf`, `cdf`, `logcdf`, `quantile`, and complement overloads for `cdf`, `logcdf`, and `quantile` via `complemented2_type`.
- Summary statistics include `mean`, `standard_deviation`, `mode`, `median`, `skewness`, `kurtosis`, `kurtosis_excess`, and `entropy`.

## Control Flow

Construction initializes the location and scale, then calls `check_parameters()` to validate scale and location through Boost.Math common error handling. Most non-member functions repeat this validation through `dist.check_parameters()` before computing results.

`pdf()` handles infinities as zero density, validates `x`, then computes `exp(-abs(x - location) / scale) / (2 * scale)`. `cdf()` branches at the location: below the location it returns half the left exponential tail; at or above the location it returns one minus half the right exponential tail. `quantile()` checks probability bounds, raises overflow at exact 0 and 1, and chooses the left or right inverse formula depending on whether `p < 0.5`.

`logcdf()` mirrors the CDF branch structure but returns logarithmic forms using `ln_two` and `log1p` for better behavior near the upper branch. Complement overloads invert the CDF and quantile orientation using the stored `c.param` probability or variate.

## Dependencies

The header depends on Boost.Math configuration and numeric helpers (`config.hpp`, `numeric_limits.hpp`, `tuple.hpp`), `log1p`, distribution error handling, `complement.hpp`, mathematical constants, and policy/error handling support. At the end it includes `detail/derived_accessors.hpp`, which depends on all distribution accessors being declared first.

It uses `BOOST_MATH_GPU_ENABLED`, `BOOST_MATH_IF_CONSTEXPR`, `BOOST_MATH_STD_USING`, `boost::math::pair`, `boost::math::numeric_limits`, `boost::math::constants`, and policy-driven `raise_overflow_error` behavior.

## Integration Points

This file integrates into the Boost.Math distribution API by following the usual free-function overload pattern for `pdf`, `cdf`, `quantile`, complements, range/support, and derived accessors. Consumers construct a `laplace_distribution` and call generic Boost.Math functions through overload resolution. The policy template parameter controls domain, overflow, and validation behavior consistently with other Boost.Math distributions.

Complement integration is provided through overloads accepting `complemented2_type<laplace_distribution<RealType, Policy>, RealType>`, enabling calls such as `cdf(complement(dist, x))` and `quantile(complement(dist, q))`.

## Risks

The `logpdf()` implementation names local variables as `mu = dist.scale()` and `b = dist.location()`, then uses `-abs(x-mu)/b - log(b) - log2`; this appears inconsistent with the ordinary Laplace formula, where location and scale roles should be reversed. It also falls back to `log(pdf(dist, x))` when the location is near zero, even though the divide-by-zero risk should relate to scale in the formula as written. This is a high-value area for tests or review.

The special cases in `logcdf()` and complement `logcdf()` return `0` or `1` for infinities, which are probability values rather than logarithms in some branches. This may be intentional compatibility behavior or a bug, but it should be verified because log CDF limits are normally `-inf` or `0` depending on tail.

The complement CDF logic uses sign-inverted comparisons and exponent expressions rather than delegating to the direct CDF. That keeps formulas explicit but increases the chance of branch or algebra mistakes around `x == location` and extreme values.

## Test and Build Signals

Useful tests should cover construction validation for invalid scale/location under the active policy, density and CDF values at `location`, symmetric points around `location`, probability endpoints, complement identities, infinities, and log APIs. In particular, `logpdf(dist, x)` should be compared against `log(pdf(dist, x))` for non-underflowing values and multiple nonzero locations/scales to catch parameter-order regressions.

Build signals include successful header inclusion in translation units using the distribution API, availability of `derived_accessors.hpp` after the free functions, and successful compilation with template policies and non-`double` real types.
