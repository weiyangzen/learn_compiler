# Research: sources/llvm-project/third-party/boost-math/include/boost/math/distributions/extreme_value.hpp

## Purpose

This header implements Boost.Math's extreme value, or Gumbel, distribution. It provides the templated `extreme_value_distribution<RealType, Policy>` with a finite location parameter `a` and positive finite scale parameter `b`, plus the usual distribution free functions for density, cumulative probability, inverse probability, and summary statistics.

## Important APIs/Data Structures

- `extreme_value_distribution<RealType, Policy>` stores `m_a` and `m_b` and exposes `location()` and `scale()`.
- `using extreme_value = extreme_value_distribution<double>` is the double-precision convenience alias.
- `detail::verify_scale_b()` validates that the scale is finite and greater than zero using the active Boost.Math policy.
- Public distribution functions include `range`, `support`, `pdf`, `logpdf`, `cdf`, `logcdf`, `quantile`, complemented `cdf`/`logcdf`/`quantile`, `mean`, `standard_deviation`, `mode`, `median`, `skewness`, `kurtosis`, and `kurtosis_excess`.
- C++17 deduction guides promote constructor argument types through `boost::math::tools::promote_args`.

## Control Flow

Construction stores the parameters and immediately validates scale and location through policy-based error handlers. Runtime functions repeat validation before computing results, returning the policy-produced value on failure.

The density path transforms `x` to `e = (a - x) / b` and evaluates `exp(e) * exp(-exp(e)) / b`, with an overflow guard against `exp(e)` when `e` exceeds `tools::log_max_value`. `logpdf` follows the same transform but computes `log(1 / b) + e - exp(e)`. `cdf` returns exact endpoint values for infinities, then evaluates `exp(-exp((a - x) / b))`; the complement uses `expm1` to preserve small tail accuracy. Quantiles invert the CDF as `a - log(-log(p)) * b`, while complemented quantiles use `log1p(-q)`.

Summary statistics are direct formulas: mean is `a + EulerGamma * b`, standard deviation is `pi * b / sqrt(6)`, mode is `a`, median is `a - b * ln_ln_two`, and skewness/kurtosis are distribution constants.

## Dependencies

The header depends on Boost.Math configuration, numeric limits, precision tools, constants, `log1p`, `expm1`, complement support, common distribution error handling, and policy error handling. It also includes `<cmath>`, `<utility>`, and `fwd.hpp`. `derived_accessors.hpp` is included last so generic derived operations see the distribution-specific accessors.

## Integration Points

The class participates in the generic Boost.Math distribution API through free functions found by argument-dependent lookup. It integrates with `complement(dist, value)` through `complemented2_type`, with policy customization through the `Policy` template argument, and with generic derived accessors for operations not manually supplied. The `fwd.hpp` forward declaration allows other distribution headers to reference the type without including this full implementation.

## Risks

The distribution is sensitive in the tails: `exp(exp(...))`-style formulas can underflow or overflow, so the current implementation uses partial guards and `expm1`/`log1p` for accuracy. Endpoint conventions matter because quantile at probability `0` or `1` raises overflow rather than returning finite values. `logpdf` returns `0.0f` for infinite `x`, which is unusual for a log density and may be intentional compatibility behavior or a subtle edge-case risk. Validation is repeated in each operation, so inconsistent policy configuration can change behavior at call sites.

## Test/Build Signals

This is a header-only template implementation. Build coverage comes from compiling users that instantiate `extreme_value_distribution` and call both ordinary and complemented overloads. Useful tests should cover invalid scale/location, infinite and NaN `x`, probabilities at `0` and `1`, complement-tail accuracy, and formulas for mean, standard deviation, median, and mode. No build or test command was run for this research report.
