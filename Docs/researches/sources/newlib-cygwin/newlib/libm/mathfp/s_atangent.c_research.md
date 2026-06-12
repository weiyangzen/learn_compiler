# Research: sources/newlib-cygwin/newlib/libm/mathfp/s_atangent.c

## Purpose
shared double Cody/Waite arctangent helper `atangent` for both one-argument `atan` and quadrant-aware `atan2`.

## Important APIs/Data Structures
- Exported/local functions identified in this file: `atangent`.
- Important tables/constants include `ROOT3`, `a`, `q`, `p`, used for polynomial coefficients, special values, or vector rows.

## Control Flow
The helper optionally prepares `atan2` by checking zero axes and exponent overflow/underflow, reduces the ratio into a primary interval, evaluates rational polynomial terms, adds quadrant constants, and restores signs.

## Dependencies
- Includes: `math.h`, `float.h`, `fdlibm.h`, `zmath.h`.
- Calls or references nearby mathfp/libm symbols such as `atan`, `atan2`, `atan2f`, `fabs`, `frexp`.
- Uses `errno` for domain/range reporting.

## Integration Points
- Builds into the `newlib/libm/mathfp` libm variant and supplies either a public math symbol or a private helper used by neighboring wrappers.
- Called by public wrapper files in the same directory; its ABI is declared in `zmath.h`.

## Risks
- Numerical risk is concentrated in boundary inputs: NaN/Inf propagation, signed zero, subnormals, argument-reduction limits, errno values, and bit-layout assumptions from fdlibm macros.
- The `_DOUBLE_IS_32BITS` guard means some symbols may be omitted or redirected depending on target configuration.

## Test/Build Signals
- Source size: 195 lines; report generated from this requested file only.
- Build signal is successful compilation into the mathfp libm configuration with `fdlibm.h` and, where present, `zmath.h` available.
- Runtime test signal should cover ordinary values plus NaN, infinities, signed zeros, subnormals, errno paths, and values near approximation-region cutoffs.
