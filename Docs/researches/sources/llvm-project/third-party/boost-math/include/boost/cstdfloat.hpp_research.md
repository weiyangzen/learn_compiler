# Research: sources/llvm-project/third-party/boost-math/include/boost/cstdfloat.hpp

## Purpose
This public umbrella header exposes Boost floating-point typedefs with specified widths, following the old C++14 proposal N3626. It conditionally enables libquadmath support layers for limits, `<cmath>`, streams, and complex numbers.

## Important APIs/Data Structures
The file itself defines no user types. Its API is the include surface composed from `boost/math/cstdfloat/cstdfloat_types.hpp` and optional headers for numeric limits, math functions, iostream support, and complex support.

## Control Flow
After the include guard, it always includes the core type definitions. It then includes optional libquadmath support unless disabled by `BOOST_CSTDFLOAT_NO_LIBQUADMATH_LIMITS`, `BOOST_CSTDFLOAT_NO_LIBQUADMATH_CMATH`, `BOOST_CSTDFLOAT_NO_LIBQUADMATH_IOSTREAM`, or `BOOST_CSTDFLOAT_NO_LIBQUADMATH_COMPLEX`. The iostream and complex layers enforce dependency ordering with preprocessor `#error`s. At the end, it undefines `BOOST_CSTDFLOAT_HAS_INTERNAL_FLOAT128_T` so the internal detection macro is not leaked publicly.

## Dependencies
It depends on the Boost.Math `cstdfloat` subheaders and any platform libquadmath support those subheaders require.

## Integration Points
Code includes this file as the stable public entry point for fixed-width floating types. The preprocessor switches allow build systems to trim libquadmath features or avoid unsupported platform features.

## Risks
The optional feature macros must be consistent: disabling cmath or limits while enabling dependent iostream/complex support is explicitly rejected. Platform support for `__float128` and libquadmath is inherently compiler- and library-specific.

## Test/Build Signals
Build signals are successful preprocessing under each macro combination and successful compilation of consumers using fixed-width floating typedefs plus optional limits/cmath/iostream/complex operations.
