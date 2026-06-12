# Research: sources/newlib-cygwin/newlib/libm/mathfp/sf_sineh.c

## Purpose
shared float hyperbolic sine/cosine helper `sinehf`, selected by public `sinhf` and `coshf` wrappers.

## Important APIs/Data Structures
- Exported/local functions identified in this file: `sinehf`.
- Important tables/constants include `q`, `p`, `LNV`, `INV_V2`, `V_OVER2_MINUS1`, `WBAR`, used for polynomial coefficients, special values, or vector rows.

## Control Flow
The helper classifies input, uses odd/even hyperbolic identities, switches between small direct approximations and exponential formulas by magnitude, and restores sign for sinh mode.

## Dependencies
- Includes: `float.h`, `fdlibm.h`, `zmath.h`.
- Calls or references nearby mathfp/libm symbols such as `exp`, `fabs`, `ispos`, `numtestf`.
- Uses `errno` for domain/range reporting.

## Integration Points
- Builds into the `newlib/libm/mathfp` libm variant and supplies either a public math symbol or a private helper used by neighboring wrappers.
- Called by public wrapper files in the same directory; its ABI is declared in `zmath.h`.

## Risks
- Numerical risk is concentrated in boundary inputs: NaN/Inf propagation, signed zero, subnormals, argument-reduction limits, errno values, and bit-layout assumptions from fdlibm macros.

## Test/Build Signals
- Source size: 109 lines; report generated from this requested file only.
- Build signal is successful compilation into the mathfp libm configuration with `fdlibm.h` and, where present, `zmath.h` available.
- Runtime test signal should cover ordinary values plus NaN, infinities, signed zeros, subnormals, errno paths, and values near approximation-region cutoffs.
