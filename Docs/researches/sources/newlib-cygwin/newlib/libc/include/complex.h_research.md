# Research: sources/newlib-cygwin/newlib/libc/include/complex.h

## Purpose
This header declares C99 complex arithmetic support and standard complex math functions. It exposes `_Complex`, `I`, construction macros, and libm function prototypes.

## Important APIs/data structures
It defines `complex`, `_Complex_I`, and `I`. For C11-visible builds it may define `CMPLX`, `CMPLXF`, and `CMPLXL` using Clang compound literals or GCC builtins. It declares trigonometric, hyperbolic, exponential, logarithmic, power, absolute-value, projection, real, imaginary, and conjugation functions for float, double, and long double complex types.

## Control flow
The header has no runtime control flow. Feature macros gate construction helpers and GNU-visible `clog10` extensions.

## Dependencies
It includes `sys/cdefs.h` and uses `__BEGIN_DECLS`/`__END_DECLS`, `__ISO_C_VISIBLE`, `__GNU_VISIBLE`, and compiler feature tests.

## Integration points
Libm implementations satisfy the declared symbols. Applications include this file for portable complex arithmetic declarations.

## Risks
Compiler support for C complex types is required. Historical `cabs` compatibility comments indicate possible ABI/name conflicts on older platforms.

## Test/build signals
Build tests should compile complex programs under C99/C11 and C++ visibility expectations. Libm tests should cover declared float, double, and long double variants.
