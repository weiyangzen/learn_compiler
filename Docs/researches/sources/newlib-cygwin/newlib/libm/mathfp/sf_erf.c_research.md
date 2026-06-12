# Research: sources/newlib-cygwin/newlib/libm/mathfp/sf_erf.c

## Purpose
single-precision error function implementation for `erff` and `erfcf` using fdlibm polynomial regions.

## Important APIs/Data Structures
- Exported/local functions identified in this file: `erff`, `erfcf`, `erf`, `erfc`.
- Preprocessor macros/guards visible here include `const`.

## Control Flow
The implementation dispatches by absolute-value ranges: tiny and small inputs use rational corrections for erf, mid-range inputs compute erfc with rational approximations, and large inputs approach +/-1 or 0 with underflow-aware tails.

## Dependencies
- Includes: `fdlibm.h`.
- Calls or references nearby mathfp/libm symbols such as `expf`, `fabsf`.
- Depends on fdlibm word-manipulation macros for IEEE-754 bit access.

## Integration Points
- Builds into the `newlib/libm/mathfp` libm variant and supplies either a public math symbol or a private helper used by neighboring wrappers.

## Risks
- Numerical risk is concentrated in boundary inputs: NaN/Inf propagation, signed zero, subnormals, argument-reduction limits, errno values, and bit-layout assumptions from fdlibm macros.
- The `_DOUBLE_IS_32BITS` guard means some symbols may be omitted or redirected depending on target configuration.

## Test/Build Signals
- Source size: 246 lines; report generated from this requested file only.
- Build signal is successful compilation into the mathfp libm configuration with `fdlibm.h` and, where present, `zmath.h` available.
- Runtime test signal should cover ordinary values plus NaN, infinities, signed zeros, subnormals, errno paths, and values near approximation-region cutoffs.
