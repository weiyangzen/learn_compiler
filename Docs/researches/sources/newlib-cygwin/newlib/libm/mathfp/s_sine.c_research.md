# Research: sources/newlib-cygwin/newlib/libm/mathfp/s_sine.c

## Purpose
shared double Cody/Waite sine/cosine helper `sine`, selected by public `sin` and `cos` wrappers.

## Important APIs/Data Structures
- Exported/local functions identified in this file: `sine`.
- Important tables/constants include `HALF_PI`, `ONE_OVER_PI`, `r`, `YMAX`, used for polynomial coefficients, special values, or vector rows.

## Control Flow
The helper classifies NaN/Inf, maps cosine onto sine by adding pi/2, performs pi-based argument reduction, evaluates an odd polynomial around zero, and applies the computed sign.

## Dependencies
- Includes: `math.h`, `fdlibm.h`, `zmath.h`.
- Calls or references nearby mathfp/libm symbols such as `cos`, `cosf`, `fabs`, `numtest`, `sin`, `sinf`.
- Uses `errno` for domain/range reporting.

## Integration Points
- Builds into the `newlib/libm/mathfp` libm variant and supplies either a public math symbol or a private helper used by neighboring wrappers.
- Called by public wrapper files in the same directory; its ABI is declared in `zmath.h`.

## Risks
- Numerical risk is concentrated in boundary inputs: NaN/Inf propagation, signed zero, subnormals, argument-reduction limits, errno values, and bit-layout assumptions from fdlibm macros.
- The `_DOUBLE_IS_32BITS` guard means some symbols may be omitted or redirected depending on target configuration.

## Test/Build Signals
- Source size: 153 lines; report generated from this requested file only.
- Build signal is successful compilation into the mathfp libm configuration with `fdlibm.h` and, where present, `zmath.h` available.
- Runtime test signal should cover ordinary values plus NaN, infinities, signed zeros, subnormals, errno paths, and values near approximation-region cutoffs.
