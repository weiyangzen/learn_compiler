# Research: sources/llvm-project/third-party/boost-math/include/boost/math/tr1.hpp

## Purpose
This header exposes Boost.Math's TR1/C99 math compatibility surface. In C++ it declares exported `boost_*` C-linkage entry points under `boost::math::tr1` and then provides inline overloaded TR1-style wrappers that forward to those exported symbols. In C mode it falls through to C macro support from `boost/math/tr1_c_macros.ipp`.

## Important APIs/data structures
The main API is a large set of function declarations and wrappers for C99 functions such as `acosh`, `asinh`, `atanh`, `cbrt`, `copysign`, `erf`, `erfc`, `expm1`, `fmax`, `fmin`, `hypot`, `lgamma`, `llround`, `log1p`, `lround`, `nextafter`, `nexttoward`, `round`, `tgamma`, and `trunc`, plus TR1 special functions such as associated Laguerre/Legendre, beta, elliptic integrals, Bessel/Neumann functions, exponential integral, Hermite/Laguerre/Legendre polynomials, Riemann zeta, and spherical functions. It also defines `float_t` and `double_t` when platform headers do not provide usable definitions.

## Control flow
Most behavior is compile-time selection. Preprocessor logic sets import/export attributes, C99 throw specifications, auto-link library names, `float_t`/`double_t` typedefs, and C versus C++ branches. Runtime wrappers are one-line inline functions that call the corresponding exported `boost_*` symbol; template overloads promote arithmetic arguments through `boost::math::tools::promote_args`.

## Dependencies
The file includes `<math.h>`, `boost/math/tools/is_standalone.hpp`, `boost/math/tools/assert.hpp`, `boost/config.hpp`, `boost/config/auto_link.hpp` when auto-linking is enabled, and `boost/math/tools/promotion.hpp` for C++ overload promotion. It depends on Boost symbol import/export macros and optional `BOOST_MATH_NO_LONG_DOUBLE_MATH_FUNCTIONS`.

## Integration points
This header is a public compatibility include for users expecting TR1 names while linking to Boost.Math TR1/C99 binary libraries. Auto-link sections reference `boost_math_c99`, `boost_math_c99f`, `boost_math_c99l`, `boost_math_tr1`, `boost_math_tr1f`, and `boost_math_tr1l`.

## Risks
The API is highly preprocessor-sensitive: standalone mode, dynamic linking flags, long-double support, GLIBC throw specs, and C versus C++ compilation all change declarations. Name hiding and platform math macros are mitigated by `BOOST_MATH_PREVENT_MACRO_SUBSTITUTION`, but changes can still break ABI or overload resolution. Disabled `#if 0` declarations show intentionally unsupported C99/TR1 functions.

## Test/build signals
Build validation should cover C++ inclusion, C inclusion, dynamic/static link modes, standalone mode, and long-double-disabled builds. Link failures against the TR1/C99 libraries or compile errors in promoted overloads are the main integration signals.
