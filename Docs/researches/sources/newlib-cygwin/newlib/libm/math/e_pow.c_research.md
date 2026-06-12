# Research: sources/newlib-cygwin/newlib/libm/math/e_pow.c

## Purpose
Implements the portable fdlibm double-precision kernel for power.

## Important APIs/Data Structures
Exports None visible in this file.. Important constants/data visible in this file include `one`, `L1`, `L2`, `L3`, `L4`, `L5`, `L6`, `P1`, `P2`, `P3`, `P4`, `P5`; fdlibm word-access macros and polynomial coefficient tables are central data structures for these kernels.

## Control Flow
Control flow separates exceptional values and overflow/underflow-prone ranges from the main approximation, then combines polynomial/rational evaluation with scaling or reduction logic.

## Dependencies
Includes `fdlibm.h`, `math_config.h`. Observed helper calls/macros include `__ieee754_pow`, `__ieee754_sqrt`, `SET_LOW_WORD`, `GET_HIGH_WORD`, `SET_HIGH_WORD`.

## Integration Points
These `e_`/`ef_` files are low-level IEEE kernels used by wrapper functions and by other math routines; they are listed in `libm/math/Makefile.inc` for portable libm builds.

## Risks
Risks are numerical rather than structural: coefficient changes, word-mask mistakes, or altered branch thresholds can break ulp accuracy and IEEE edge-case behavior. Several kernels intentionally raise invalid/overflow/underflow through arithmetic expressions, so simplifying code can remove required floating-point signals.

## Test/Build Signals
Build signal is successful compilation with `fdlibm.h`. Runtime signals should include fdlibm conformance vectors for normal ranges, exact boundary values, signed zeros, infinities, NaNs, subnormals, and domain-error cases.

## Source Notes
The listed source has 323 lines. Local includes: `fdlibm.h`, `math_config.h`. Local exported/defined functions detected: None visible in this file..

