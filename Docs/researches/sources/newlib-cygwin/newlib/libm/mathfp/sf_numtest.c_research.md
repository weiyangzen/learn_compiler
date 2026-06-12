# Research: sources/newlib-cygwin/newlib/libm/mathfp/sf_numtest.c

## Purpose
float special-value classifier `numtestf` plus a double forwarding symbol for 32-bit-double configurations.

## Important APIs/Data Structures
- Exported/local functions identified in this file: `numtestf`, `numtest`.

## Control Flow
The classifier inspects the input representation and returns one of the private numeric-class constants so higher-level helpers can centralize NaN/Inf handling.

## Dependencies
- Includes: `fdlibm.h`, `zmath.h`.

## Integration Points
- Builds into the `newlib/libm/mathfp` libm variant and supplies either a public math symbol or a private helper used by neighboring wrappers.
- Called by public wrapper files in the same directory; its ABI is declared in `zmath.h`.

## Risks
- Numerical risk is concentrated in boundary inputs: NaN/Inf propagation, signed zero, subnormals, argument-reduction limits, errno values, and bit-layout assumptions from fdlibm macros.
- The `_DOUBLE_IS_32BITS` guard means some symbols may be omitted or redirected depending on target configuration.

## Test/Build Signals
- Source size: 62 lines; report generated from this requested file only.
- Build signal is successful compilation into the mathfp libm configuration with `fdlibm.h` and, where present, `zmath.h` available.
- Runtime test signal should cover ordinary values plus NaN, infinities, signed zeros, subnormals, errno paths, and values near approximation-region cutoffs.
