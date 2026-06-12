# Research: sources/newlib-cygwin/newlib/libm/mathfp/s_sqrt.c

## Purpose
computes double square root using fdlibm bit-level normalization and iterative bit-by-bit refinement.

## Important APIs/Data Structures
- Exported/local functions identified in this file: `sqrt`.

## Control Flow
computes double square root using fdlibm bit-level normalization and iterative bit-by-bit refinement.

## Dependencies
- Includes: `math.h`, `fdlibm.h`, `zmath.h`.
- Calls or references nearby mathfp/libm symbols such as `frexp`, `ispos`, `ldexp`, `numtest`, `sqrtf`.
- Uses `errno` for domain/range reporting.

## Integration Points
- Builds into the `newlib/libm/mathfp` libm variant and supplies either a public math symbol or a private helper used by neighboring wrappers.

## Risks
- Numerical risk is concentrated in boundary inputs: NaN/Inf propagation, signed zero, subnormals, argument-reduction limits, errno values, and bit-layout assumptions from fdlibm macros.
- The `_DOUBLE_IS_32BITS` guard means some symbols may be omitted or redirected depending on target configuration.
- Bit-level code is sensitive to word order, exponent constants, signed zero, and subnormal normalization.

## Test/Build Signals
- Source size: 123 lines; report generated from this requested file only.
- Build signal is successful compilation into the mathfp libm configuration with `fdlibm.h` and, where present, `zmath.h` available.
- Runtime test signal should cover ordinary values plus NaN, infinities, signed zeros, subnormals, errno paths, and values near approximation-region cutoffs.
