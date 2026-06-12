# Research: sources/llvm-project/third-party/boost-math/include/boost/math/cstdfloat/cstdfloat_limits.hpp

## Purpose

This header supplies `std::numeric_limits` support for Boost's internal 128-bit floating type when the standard library does not already provide suitable float128 limits. It makes `boost::float128_t` usable by generic numeric code that queries precision, exponent bounds, infinities, NaNs, denormal support, and rounding traits.

## Important APIs and Data Structures

- `std::numeric_limits<boost::math::cstdfloat::detail::float_internal128_t>` is specialized with IEEE binary128 constants.
- Key values include `digits = 113`, `digits10 = 33`, `max_digits10 = 36`, radix 2, exponent ranges, `is_iec559 = true`, `has_infinity = true`, `has_quiet_NaN = true`, and `has_denorm = denorm_present`.
- The specialization uses cstdfloat macros such as `BOOST_CSTDFLOAT_FLOAT128_MIN`, `BOOST_CSTDFLOAT_FLOAT128_MAX`, `BOOST_CSTDFLOAT_FLOAT128_EPS`, `BOOST_CSTDFLOAT_FLOAT128_DENORM_MIN`, and `BOOST_FLOAT128_C`.
- `quiet_NaN()` is synthesized from `-sqrtq(-1)`/`-__sqrtq(-1)` through `BOOST_CSTDFLOAT_FLOAT128_SQRT`.

## Control Flow

The header includes cstdfloat types, marks GCC float128 builds as system headers to silence literal suffix warnings, and gates the specialization on internal float128 support, `BOOST_MATH_USE_FLOAT128`, active libquadmath support, and either no `_GLIBCXX_RELEASE` macro or a libstdc++ release older than 14. Inside the gate it includes `<limits>`, declares the compiler-specific square-root function, and defines the `numeric_limits` specialization.

## Dependencies

- `cstdfloat_types.hpp` defines `float_internal128_t` and binary128 literal/min/max macros.
- `boost/math/tools/nothrow.hpp` supplies the nothrow annotation for the C ABI sqrt declaration.
- The global quadmath sqrt symbol must exist for `quiet_NaN()`.
- The implementation is aware of standard-library evolution through `_GLIBCXX_RELEASE`, avoiding the specialization when newer libstdc++ is expected to provide it.

## Integration Points

`cstdfloat_cmath.hpp`, `cstdfloat_iostream.hpp`, `cstdfloat_complex_std.hpp`, and generic Boost.Math code rely on this specialization for numeric bounds and classification-adjacent behavior. `cstdfloat_types.hpp` explicitly skips its own static assertions for internal float128 and delegates numeric-limits support to this header.

## Risks

- If the standard library already provides an incompatible or partial specialization and the feature gate fails to detect it, duplicate specialization or behavioral mismatch can occur.
- `quiet_NaN()` depends on sqrt of a negative value, so a missing or broken quadmath sqrt affects numeric-limits behavior.
- `has_signaling_NaN` is set false and `signaling_NaN()` returns zero, which may be surprising to generic code expecting signaling NaN support for IEC559 types.
- The decimal exponent approximations use integer arithmetic based on 301/1000; they are conventional but should be validated against binary128 expectations.

## Test and Build Signals

Compilation with older libstdc++ plus `BOOST_MATH_USE_FLOAT128` should instantiate `std::numeric_limits<float_internal128_t>` without duplicate specialization errors. Tests should assert the binary128 digits/exponents, min/max/lowest ordering, epsilon, denorm minimum, infinity, quiet NaN classification, and behavior under libstdc++ 14-or-newer configurations where this specialization is intentionally skipped.
