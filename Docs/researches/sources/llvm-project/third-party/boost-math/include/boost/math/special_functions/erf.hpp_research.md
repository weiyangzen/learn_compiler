# Research: sources/llvm-project/third-party/boost-math/include/boost/math/special_functions/erf.hpp

## Purpose

This header implements Boost.Math `erf` and `erfc` for generic real types, with policy-aware overloads and precision-specific approximations. Under the NVRTC configuration it instead forwards to device/global C math functions.

The non-NVRTC implementation selects approximation strategies by precision and magnitude: near-zero series, rational approximations over several intervals, and asymptotic behavior for large arguments.

## Important APIs and Data Structures

Public APIs:

- `erf(T z)` and `erf(T z, Policy const&)`.
- `erfc(T z)` and `erfc(T z, Policy const&)`.
- NVRTC-specific overloads forwarding to `::erf`, `::erff`, `::erfc`, and `::erfcf`.

Internal APIs and structures:

- `detail::erf_imp(z, invert, pol, tag)` computes either `erf` or `erfc` depending on `invert`.
- Precision-specialized overloads exist for tags `53`, `64`, and `113`, plus a generic tag path.
- `detail::erf_series_near_zero` and `erf_series_near_zero_sum` compute the small-argument series with Kahan summation.
- `detail::erf_asympt_series_t` and `erf_asymptotic_limit` support generic asymptotic handling.

Important type machinery:

- `policies::precision` selects tags.
- `policies::normalise` disables float/double promotion for forwarding and configures discrete quantile/assert behavior.
- `tools::promote_args`, `policies::evaluation`, and `checked_narrowing_cast` provide the standard Boost.Math wrapper pattern.

## Control Flow

The public `erf` wrapper promotes the input, computes a precision tag from `policies::precision`, and calls `detail::erf_imp(z, false, forwarding_policy, tag)`. `erfc` follows the same path with `invert == true`.

All implementations reject NaN through a policy-controlled domain error. Negative arguments are handled by symmetry: `erf(-z) = -erf(z)`, while `erfc` uses identities such as `2 - erfc(abs(z))` or `1 + erf(abs(z))` depending on magnitude and precision path.

For small positive `z`, the implementation uses either a direct linear result, a near-zero series, or rational approximations in `z^2`. For medium and large `z`, precision-specific branches select polynomial/rational coefficients over intervals such as below 1.5, 2.5, 4.5, and wider intervals for 113-bit precision. Many branches split `z` into high and low parts to compute `exp(-z*z)` with reduced error. For very large values, `erf` approaches 1 and `erfc` approaches 0.

## Dependencies

This header depends on Boost.Math tools for rational and polynomial evaluation, series summation, precision tags, constants, error handling, and floating-point classification. It uses standard math operations including `exp`, `fabs`, and related functions through Boost.Math configuration macros.

The listed file itself shows dependencies on policy normalization, precision selection, constants such as `two_div_root_pi`, and tools used for evaluated coefficient arrays.

## Integration Points

`erf` and `erfc` are public Boost.Math special functions. Other probability and distribution code commonly depends on them, although this report is limited to this header. The policy interface makes them compatible with Boost.Math's configurable error and promotion behavior.

The NVRTC section provides GPU compilation integration by using C math functions directly when the richer generic implementation is unavailable.

## Risks

The coefficient tables and interval thresholds are the core accuracy surface. Any change to them can introduce localized error spikes. The `invert` flag couples `erf` and `erfc` in one implementation, so a branch that is correct for one may be wrong for the other if the complement identities are changed.

Negative-argument handling for `erfc` is sensitive because cancellation can occur when subtracting from 2 or adding to 1. The high/low square splitting in tail branches is important for preserving accuracy in `exp(-z*z)`.

## Test and Build Signals

Build signals include instantiation for `float`, `double`, `long double`, high-precision types that select the generic or 113-bit paths, explicit policies, and NVRTC-compatible builds where applicable. Numerical tests should cover NaN policy handling, `z = 0`, tiny `z`, interval boundaries, negative arguments, large positive and negative tails, and complement consistency between `erf(z)` and `erfc(z)`.
