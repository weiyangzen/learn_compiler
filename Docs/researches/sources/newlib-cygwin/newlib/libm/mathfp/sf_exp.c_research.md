# Research: sources/newlib-cygwin/newlib/libm/mathfp/sf_exp.c

## Purpose
computes float exponential by range reduction, polynomial approximation, and `ldexpf` reconstruction.

## Important APIs/Data Structures
- Exported/local functions identified in this file: `expf`, `exp`.
- Important tables/constants include `INV_LN2`, `LN2`, `p`, `q`, used for polynomial coefficients, special values, or vector rows.

## Control Flow
computes float exponential by range reduction, polynomial approximation, and `ldexpf` reconstruction.

## Dependencies
- Includes: `float.h`, `fdlibm.h`, `zmath.h`.
- Calls or references nearby mathfp/libm symbols such as `isposf`, `ldexpf`, `numtestf`.
- Uses `errno` for domain/range reporting.

## Integration Points
- Builds into the `newlib/libm/mathfp` libm variant and supplies either a public math symbol or a private helper used by neighboring wrappers.

## Risks
- Numerical risk is concentrated in boundary inputs: NaN/Inf propagation, signed zero, subnormals, argument-reduction limits, errno values, and bit-layout assumptions from fdlibm macros.
- The `_DOUBLE_IS_32BITS` guard means some symbols may be omitted or redirected depending on target configuration.

## Test/Build Signals
- Source size: 91 lines; report generated from this requested file only.
- Build signal is successful compilation into the mathfp libm configuration with `fdlibm.h` and, where present, `zmath.h` available.
- Runtime test signal should cover ordinary values plus NaN, infinities, signed zeros, subnormals, errno paths, and values near approximation-region cutoffs.
