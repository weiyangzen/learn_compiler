# Research: sources/llvm-project/third-party/boost-math/include/boost/math/special_functions/expm1.hpp

## Purpose

This header implements Boost.Math `expm1`, the accurate computation of `exp(x) - 1`, with policy-aware overloads and special handling for standard floating types, extended fixed-width floating types, and NVRTC builds.

For generic nonstandard precision it uses a Taylor series or rational approximations near zero, while deferring to `std::expm1` for native float, double, and long double where appropriate.

## Important APIs and Data Structures

Public APIs:

- `expm1(T x)` evaluates with the default policy.
- `expm1(T x, Policy const&)` evaluates with explicit policy control.
- Specialized policy overloads exist for `float`, `double`, `long double`, and C++ fixed-width floating types when available.
- NVRTC-specific overloads forward to `::expm1` and `::expm1f`.

Internal APIs and structures:

- `detail::expm1_series<T>` generates Taylor terms `x^k / k!`.
- `detail::expm1_imp(x, tag, pol)` implements generic or precision-tagged evaluation.
- Tags include `0` for generic series, `53`, `64`, and `113` for rational approximations.

Important type machinery:

- `policies::precision` selects the implementation tag.
- `policies::normalise` disables unwanted promotion in the forwarding policy.
- `tools::promote_args`, `policies::evaluation`, and `checked_narrowing_cast` manage public return behavior.

## Control Flow

The generic public template chooses a precision tag from the policy precision and calls `detail::expm1_imp` with the evaluation type.

All implementation paths check for NaN and raise a policy-controlled domain error unless the native overload's policy says such errors can be ignored or handled through errno. For `|x| > 0.5`, they use ordinary `exp(x) - 1`, with an overflow check against `log_max_value<T>()`. Large negative inputs return `-1`.

For tiny `|x| < epsilon`, the result is `x`. For intermediate small values, the generic tag sums the Taylor series. The 53-, 64-, and 113-bit paths evaluate rational approximations of the form `x * Y + x * P(x) / Q(x)`.

Native `float`, `double`, and available `long double` overloads perform policy pre-checks and then call `std::expm1`. Fixed-width float overloads delegate to the nearest native type or to the 113-bit implementation for true `std::float128_t`.

## Dependencies

This header includes and depends on:

- `tools/series.hpp` for Taylor summation.
- `tools/precision.hpp`, `tools/big_constant.hpp`, `tools/rational.hpp`, and `tools/numeric_limits.hpp` for precision-specific approximations.
- `fpclassify.hpp` for NaN checks.
- `policies/error_handling.hpp` for domain and overflow behavior.
- Standard `std::expm1` and `exp` functions.

## Integration Points

`expm1` is a public Boost.Math special function used wherever cancellation in `exp(x)-1` matters. The header integrates with Boost.Math's policy and promotion system and with C++ standard-library math when available.

The NVRTC branch provides GPU-oriented fallback by bypassing the generic Boost.Math machinery and directly calling C math functions.

## Risks

Near zero, accuracy depends on staying out of the naive `exp(x)-1` path. The `0.5` threshold and rational coefficients are therefore important. Overflow behavior is split between generic and native overloads; policy pre-checks must remain aligned with `std::expm1` behavior.

The 113-bit implementation contains a duplicated overflow-return line in the positive-overflow branch. It is unreachable after the first return, but it is a maintenance signal to review carefully before edits.

## Test and Build Signals

Build tests should cover generic templates, native `float`/`double`/`long double`, fixed-width floating types when the platform exposes them, and NVRTC configuration when relevant. Numerical tests should cover NaN policy behavior, tiny positive and negative values, values around `0.5`, large negative saturation to `-1`, and positive overflow near `log_max_value`.
