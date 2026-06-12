# Research: sources/newlib-cygwin/newlib/libm/math/e_jn.c

## Purpose
Implements the portable fdlibm double-precision kernel for integer-order Bessel functions Jn/Yn.

## Important APIs/Data Structures
Exports None visible in this file.. Important constants/data visible in this file include `one`; fdlibm word-access macros and polynomial coefficient tables are central data structures for these kernels.

## Control Flow
Control flow partitions by magnitude and sign, handles zero/infinity/NaN cases, and selects rational approximations or recurrence/asymptotic formulas for Bessel behavior.

## Dependencies
Includes `fdlibm.h`. Observed helper calls/macros include `__ieee754_jn`, `__ieee754_yn`, `__ieee754_j0`, `__ieee754_j1`, `__ieee754_sqrt`, `__ieee754_log`, `__ieee754_y0`, `__ieee754_y1`, `GET_HIGH_WORD`.

## Integration Points
These `e_`/`ef_` files are low-level IEEE kernels used by wrapper functions and by other math routines; they are listed in `libm/math/Makefile.inc` for portable libm builds.

## Risks
Risks are numerical rather than structural: coefficient changes, word-mask mistakes, or altered branch thresholds can break ulp accuracy and IEEE edge-case behavior. Several kernels intentionally raise invalid/overflow/underflow through arithmetic expressions, so simplifying code can remove required floating-point signals.

## Test/Build Signals
Build signal is successful compilation with `fdlibm.h`. Runtime signals should include fdlibm conformance vectors for normal ranges, exact boundary values, signed zeros, infinities, NaNs, subnormals, and domain-error cases.

## Source Notes
The listed source has 282 lines. Local includes: `fdlibm.h`. Local exported/defined functions detected: None visible in this file..

