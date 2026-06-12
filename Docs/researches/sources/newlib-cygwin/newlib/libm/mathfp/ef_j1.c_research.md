# Research: sources/newlib-cygwin/newlib/libm/mathfp/ef_j1.c

## Purpose
single-precision fdlibm Bessel order-one implementation for `j1f` and `y1f`, paralleling the double Bessel logic with float constants and helper approximations.

## Important APIs/Data Structures
- Exported/local functions identified in this file: `j1f`, `y1f`.
- Important tables/constants include `zero`, `U0`, `V0`, `pr8`, `ps8`, `pr5`, `ps5`, `pr3`, `ps3`, `pr2`, `ps2`, `qr8`, used for polynomial coefficients, special values, or vector rows.

## Control Flow
`j1`/`j1f` split at |x|=2: tiny values return x/2, small values use rational R/S in x*x, large values use sin/cos combinations with `pone`/`qone`; `y1`/`y1f` reject x<=0 and use matching small/large approximations.

## Dependencies
- Includes: `fdlibm.h`.
- Calls or references nearby mathfp/libm symbols such as `cos`, `cosf`, `fabsf`, `j1`, `logf`, `sin`, `sinf`, `sqrt`, `sqrtf`, `y1`.

## Integration Points
- Builds into the `newlib/libm/mathfp` libm variant and supplies either a public math symbol or a private helper used by neighboring wrappers.

## Risks
- Numerical risk is concentrated in boundary inputs: NaN/Inf propagation, signed zero, subnormals, argument-reduction limits, errno values, and bit-layout assumptions from fdlibm macros.
- Bessel code is sensitive around roots, recurrence direction, cancellation in sin/cos combinations, and x<=0 behavior for Y functions.

## Test/Build Signals
- Source size: 439 lines; report generated from this requested file only.
- Build signal is successful compilation into the mathfp libm configuration with `fdlibm.h` and, where present, `zmath.h` available.
- Runtime test signal should cover ordinary values plus NaN, infinities, signed zeros, subnormals, errno paths, and values near approximation-region cutoffs.
