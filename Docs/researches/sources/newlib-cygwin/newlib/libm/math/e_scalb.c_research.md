# Research: sources/newlib-cygwin/newlib/libm/math/e_scalb.c

## Purpose
Implements the portable fdlibm double-precision kernel for scale by floating exponent.

## Important APIs/Data Structures
Exports None visible in this file.. Important constants/data visible in this file include `INT_MAX`; fdlibm word-access macros and polynomial coefficient tables are central data structures for these kernels.

## Control Flow
Control flow works mostly on exponent and significand fields, with early exits for invalid operands and bitwise loops or scaling steps for the requested IEEE operation.

## Dependencies
Includes `fdlibm.h`. Observed helper calls/macros include `__ieee754_scalb`.

## Integration Points
These `e_`/`ef_` files are low-level IEEE kernels used by wrapper functions and by other math routines; they are listed in `libm/math/Makefile.inc` for portable libm builds.

## Risks
Risks are numerical rather than structural: coefficient changes, word-mask mistakes, or altered branch thresholds can break ulp accuracy and IEEE edge-case behavior. Several kernels intentionally raise invalid/overflow/underflow through arithmetic expressions, so simplifying code can remove required floating-point signals.

## Test/Build Signals
Build signal is successful compilation with `fdlibm.h`. Runtime signals should include fdlibm conformance vectors for normal ranges, exact boundary values, signed zeros, infinities, NaNs, subnormals, and domain-error cases.

## Source Notes
The listed source has 61 lines. Local includes: `fdlibm.h`. Local exported/defined functions detected: None visible in this file..

