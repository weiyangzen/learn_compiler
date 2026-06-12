# Research: sources/newlib-cygwin/newlib/libm/mathfp/s_numtest.c

## Purpose
double special-value classifier `numtest` used by mathfp helpers to distinguish finite numbers, infinities, and NaNs.

## Important APIs/Data Structures
- Exported/local functions identified in this file: `numtest`.

## Control Flow
The classifier inspects the input representation and returns one of the private numeric-class constants so higher-level helpers can centralize NaN/Inf handling.

## Dependencies
- Includes: `fdlibm.h`, `zmath.h`.
- Depends on fdlibm word-manipulation macros for IEEE-754 bit access.

## Integration Points
- Builds into the `newlib/libm/mathfp` libm variant and supplies either a public math symbol or a private helper used by neighboring wrappers.
- Called by public wrapper files in the same directory; its ABI is declared in `zmath.h`.

## Risks
- Numerical risk is concentrated in boundary inputs: NaN/Inf propagation, signed zero, subnormals, argument-reduction limits, errno values, and bit-layout assumptions from fdlibm macros.
- The `_DOUBLE_IS_32BITS` guard means some symbols may be omitted or redirected depending on target configuration.

## Test/Build Signals
- Source size: 57 lines; report generated from this requested file only.
- Build signal is successful compilation into the mathfp libm configuration with `fdlibm.h` and, where present, `zmath.h` available.
- Runtime test signal should cover ordinary values plus NaN, infinities, signed zeros, subnormals, errno paths, and values near approximation-region cutoffs.
