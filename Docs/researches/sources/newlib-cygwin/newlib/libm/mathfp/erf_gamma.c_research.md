# Research: sources/newlib-cygwin/newlib/libm/mathfp/erf_gamma.c

## Purpose
compatibility wrapper exposing `gammaf` as the logarithmic gamma function through `lgammaf`.

## Important APIs/Data Structures
- Exported/local functions identified in this file: `gammaf`, `gammaf_r`.

## Control Flow
The file follows a direct libm implementation flow: classify edge cases, reduce the argument when needed, evaluate a polynomial/rational or bit-level core, restore sign/quadrant, and return the libm result.

## Dependencies
- Includes: `fdlibm.h`.
- Calls or references nearby mathfp/libm symbols such as `expf`, `lgammaf_r`.
- Integrates with newlib reentrancy state through `_REENT_SIGNGAM(_REENT)`.

## Integration Points
- Builds into the `newlib/libm/mathfp` libm variant and supplies either a public math symbol or a private helper used by neighboring wrappers.
- Layers gamma-family compatibility symbols over `lgamma`/`lgammaf` behavior and sign handling.

## Risks
- Numerical risk is concentrated in boundary inputs: NaN/Inf propagation, signed zero, subnormals, argument-reduction limits, errno values, and bit-layout assumptions from fdlibm macros.
- Gamma code is sensitive near poles at nonpositive integers, reflection sign, overflow thresholds, and global versus reentrant sign state.

## Test/Build Signals
- Source size: 39 lines; report generated from this requested file only.
- Build signal is successful compilation into the mathfp libm configuration with `fdlibm.h` and, where present, `zmath.h` available.
- Runtime test signal should cover ordinary values plus NaN, infinities, signed zeros, subnormals, errno paths, and values near approximation-region cutoffs.
