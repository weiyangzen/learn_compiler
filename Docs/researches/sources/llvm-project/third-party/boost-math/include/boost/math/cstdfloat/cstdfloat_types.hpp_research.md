# Research: sources/llvm-project/third-party/boost-math/include/boost/math/cstdfloat/cstdfloat_types.hpp

## Purpose

This header detects and defines Boost fixed-width floating-point typedefs such as `boost::float32_t`, `boost::float64_t`, `boost::float80_t`, `boost::float128_t`, their `float_fast*`/`float_least*` aliases, and `boost::floatmax_t`. It also defines literal and min/max macros for the detected widths and optionally creates an internal `__float128`/`_Quad` type when compiler and Boost configuration allow libquadmath-backed binary128 support.

## Important APIs and Data Structures

- Detection macros track available widths: `BOOST_CSTDFLOAT_HAS_FLOAT16_NATIVE_TYPE`, `BOOST_CSTDFLOAT_HAS_FLOAT32_NATIVE_TYPE`, `BOOST_CSTDFLOAT_HAS_FLOAT64_NATIVE_TYPE`, `BOOST_CSTDFLOAT_HAS_FLOAT80_NATIVE_TYPE`, `BOOST_CSTDFLOAT_HAS_FLOAT128_NATIVE_TYPE`, and `BOOST_CSTDFLOAT_MAXIMUM_AVAILABLE_WIDTH`.
- Literal macros such as `BOOST_FLOAT32_C`, `BOOST_FLOAT64_C`, `BOOST_FLOAT80_C`, `BOOST_FLOAT128_C`, and `BOOST_FLOATMAX_C` attach the correct suffix for the selected backing type.
- Min/max macros such as `BOOST_FLOAT_FAST64_MIN`, `BOOST_FLOAT_LEAST64_MAX`, and `BOOST_FLOATMAX_MAX` publish bounds for downstream headers.
- `boost::math::cstdfloat::detail::float_internal128_t` aliases `__float128` on GCC or `_Quad` on Intel when no native 128-bit type has already been detected and `BOOST_MATH_USE_FLOAT128` is enabled.
- Public typedefs in `namespace boost` expose `float16_t`, `float32_t`, `float64_t`, `float80_t`, `float128_t`, `float_fast*`, `float_least*`, and `floatmax_t` where available.

## Control Flow

The header first requires radix-2 floating-point support. It then checks `<cfloat>` macros for `float`, `double`, and, unless long-double math is disabled, `long double`. Each check compares mantissa digits and exponent range against expected IEEE-like widths and assigns the first matching built-in type for each width.

If no native binary128 type was detected, the header checks `BOOST_MATH_USE_FLOAT128` and libquadmath availability, defines `float_internal128_t`, updates the 128-bit availability macros, and defines binary128 constants with the `Q` suffix. It then derives `fast`, `least`, and `floatmax` min/max macros from the detected widths. Finally, it emits the public Boost typedefs and validates native built-in typedefs with `static_assert` against `std::numeric_limits`.

## Dependencies

- Standard headers: `<cfloat>` for compile-time floating characteristics and `<limits>` for validation.
- Boost config: `boost/math/tools/config.hpp` supplies `BOOST_MATH_USE_FLOAT128` and long-double/math feature controls.
- Later cstdfloat headers depend on the macros and `float_internal128_t` defined here.

## Integration Points

This is the base of the cstdfloat stack. `cstdfloat_limits.hpp` specializes numeric limits for `float_internal128_t`; `cstdfloat_cmath.hpp` declares and wraps quadmath functions for that type; `cstdfloat_iostream.hpp` and complex support build on both. It also feeds `boost/cstdfloat.hpp`, which is included by other Boost.Math code such as autodiff.

## Risks

- Type detection is based on `<cfloat>` mantissa/exponent macros and assumes IEC559-style binary formats; unusual ABIs may be misdetected or rejected.
- The header treats least and fast aliases as identical to the fixed-width type, which is simple but may not reflect platform performance preferences.
- Long-double detection is disabled when `BOOST_MATH_NO_LONG_DOUBLE_MATH_FUNCTIONS` is defined, so available hardware widths may be intentionally ignored.
- Internal binary128 support relies on compiler-specific `__float128` or `_Quad`, `Q` literals, and libquadmath availability.
- The header undefines several internal detection macros at the end; downstream code must rely on the exported typedefs and persistent cstdfloat macros, not on the cleared internal probes.

## Test and Build Signals

Build tests should cover normal IEEE `float`/`double` platforms, long-double-enabled and long-double-disabled configurations, GCC `__float128`, Intel `_Quad`, and no-float128 builds. Compile-time tests should assert typedef existence, `std::numeric_limits` properties for native widths, literal macro usability, `floatmax_t` selection, and failure behavior on non-radix-2 or unsupported configurations.
