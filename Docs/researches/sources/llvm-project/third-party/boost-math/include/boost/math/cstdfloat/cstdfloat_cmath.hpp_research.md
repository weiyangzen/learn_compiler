# Research: sources/llvm-project/third-party/boost-math/include/boost/math/cstdfloat/cstdfloat_cmath.hpp

## Purpose

This header adds `<cmath>`-style support for Boost's internal 128-bit floating type when `BOOST_CSTDFLOAT_HAS_INTERNAL_FLOAT128_T`, `BOOST_MATH_USE_FLOAT128`, and libquadmath support are enabled. It maps compiler-specific quadmath symbols to portable Boost wrapper names, declares the C ABI functions, implements selected compatibility patches for broken MinGW/Cygwin libquadmath paths, then exposes the functions through `boost::math::cstdfloat::detail` and imports them into `std`.

## Important APIs and Data Structures

- `boost::math::cstdfloat::detail::pown(float_type, integer_type)` is a small exponentiation-by-squaring helper used by patched exponential routines and some synthesized functions.
- `BOOST_CSTDFLOAT_FLOAT128_*` preprocessor symbols map operations such as `sqrt`, `exp`, `pow`, `log`, trig/hyperbolic functions, classification, rounding, and `nextafter` to either GCC libquadmath names (`sqrtq`, `expq`, etc.) or Intel names (`__sqrtq`, `__expq`, etc.).
- `extern "C"` declarations provide the ABI surface for libquadmath functions over `boost::math::cstdfloat::detail::float_internal128_t`.
- Inline wrappers in `boost::math::cstdfloat::detail` implement the C++ overload set for `ldexp`, `frexp`, `fabs`, `sqrt`, `pow`, `log`, trigonometric functions, `fma`, `hypot`, `erf`, rounding, scaling, classification, and relational predicates.
- `namespace std` receives `using` declarations for the wrappers so generic code using `std::sqrt`, `std::isnan`, and related APIs can find quad overloads.

## Control Flow

The file first includes the cstdfloat type and limits headers, marks GCC float128 builds as system headers to suppress non-standard literal suffix warnings, and gates all substantive implementation behind the float128/libquadmath feature macros. It then defines `pown`, selects compiler-specific quadmath function names, declares required C functions, and conditionally uses either native libquadmath functions or patched inline replacements for broken Windows GNU environments.

The patched path builds `expm1`, `exp`, hyperbolic functions, inverse hyperbolic functions, and `tgamma` from polynomial/Pade approximations, scaling, reflection formulas, and lower-level functions. After that, the main flow is a large set of one-line wrappers that forward from Boost detail functions to the global C ABI names. The final step imports those overloads into `std`, with special handling around existing libstdc++ float128 overloads and macro-prone classification names.

## Dependencies

- Local cstdfloat headers: `cstdfloat_types.hpp` defines `float_internal128_t` and literal/min/max macros; `cstdfloat_limits.hpp` provides `std::numeric_limits` when needed.
- Standard headers: `<cstdint>`, `<cmath>`, `<stdexcept>`, `<iostream>`, `<type_traits>`, and `<memory>`.
- Boost support: `boost/math/tools/assert.hpp`, `nothrow.hpp`, and `throw_exception.hpp`.
- External runtime: GCC/Intel quadmath C symbols such as `sqrtq`, `powq`, `quadmath_snprintf`, and classification functions must be linkable unless the header branch is disabled.

## Integration Points

This header is consumed by `cstdfloat_iostream.hpp` for parsing/formatting helpers and by `cstdfloat_complex.hpp`/`cstdfloat_complex_std.hpp` for complex transcendental operations. It also underpins general Boost.Math algorithms that call `std::` math functions on `boost::float128_t`, because the header injects the float128 overloads into `std`.

## Risks

- The implementation extends `std` with overloads, which is a portability-sensitive technique and may conflict with newer standard library-provided float128 overloads.
- The code is highly macro- and compiler-version-dependent; incorrect feature detection can lead to duplicate declarations, missing overloads, or ABI mismatch with libquadmath.
- Patched MinGW routines approximate or reconstruct functions and can diverge numerically from libquadmath near singularities, overflow/underflow boundaries, infinities, and NaNs.
- `pown` has special-case handling for infinities, subnormal minima, and negative exponents; changes can affect patched exponential/gamma behavior in edge cases.
- Linking must include the quadmath runtime on platforms where the compiler does not link it implicitly.

## Test and Build Signals

Useful build signals are successful compilation with `BOOST_MATH_USE_FLOAT128`, GCC or Intel quad support, and libquadmath linked. Warnings from `-Wall -pedantic` around `Q` literals should remain suppressed by the GCC system-header pragma. Runtime tests should exercise representative wrappers (`sqrt`, `pow`, `exp`, `log`, trig/hyperbolic, classification, rounding), patched Windows GNU paths if available, and AD/complex callers that rely on `std::` overload resolution.
