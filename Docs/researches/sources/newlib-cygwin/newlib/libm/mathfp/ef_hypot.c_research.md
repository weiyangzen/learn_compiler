# Research: sources/newlib-cygwin/newlib/libm/mathfp/ef_hypot.c

## Purpose
computes float hypotenuse robustly by ordering magnitudes, scaling when exponents are far apart, and avoiding avoidable overflow/underflow.

## Important APIs/Data Structures
- Exported/local functions identified in this file: `hypotf`.
- Important tables/constants include `a`, used for polynomial coefficients, special values, or vector rows.

## Control Flow
computes float hypotenuse robustly by ordering magnitudes, scaling when exponents are far apart, and avoiding avoidable overflow/underflow.

## Dependencies
- Includes: `fdlibm.h`.
- Calls or references nearby mathfp/libm symbols such as `sqrtf`.
- Depends on fdlibm word-manipulation macros for IEEE-754 bit access.

## Integration Points
- Builds into the `newlib/libm/mathfp` libm variant and supplies either a public math symbol or a private helper used by neighboring wrappers.

## Risks
- Numerical risk is concentrated in boundary inputs: NaN/Inf propagation, signed zero, subnormals, argument-reduction limits, errno values, and bit-layout assumptions from fdlibm macros.

## Test/Build Signals
- Source size: 82 lines; report generated from this requested file only.
- Build signal is successful compilation into the mathfp libm configuration with `fdlibm.h` and, where present, `zmath.h` available.
- Runtime test signal should cover ordinary values plus NaN, infinities, signed zeros, subnormals, errno paths, and values near approximation-region cutoffs.
