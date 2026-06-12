# Research: sources/newlib-cygwin/newlib/libm/mathfp/sf_signif.c

## Purpose
rounds a float to a requested number of significant bits/digits and provides compatibility entry points.

## Important APIs/Data Structures
- Exported/local functions identified in this file: `significandf`, `significand`.

## Control Flow
rounds a float to a requested number of significant bits/digits and provides compatibility entry points.

## Dependencies
- Includes: `fdlibm.h`.
- Calls or references nearby mathfp/libm symbols such as `scalbf`.

## Integration Points
- Builds into the `newlib/libm/mathfp` libm variant and supplies either a public math symbol or a private helper used by neighboring wrappers.

## Risks
- Numerical risk is concentrated in boundary inputs: NaN/Inf propagation, signed zero, subnormals, argument-reduction limits, errno values, and bit-layout assumptions from fdlibm macros.
- The `_DOUBLE_IS_32BITS` guard means some symbols may be omitted or redirected depending on target configuration.

## Test/Build Signals
- Source size: 40 lines; report generated from this requested file only.
- Build signal is successful compilation into the mathfp libm configuration with `fdlibm.h` and, where present, `zmath.h` available.
- Runtime test signal should cover ordinary values plus NaN, infinities, signed zeros, subnormals, errno paths, and values near approximation-region cutoffs.
