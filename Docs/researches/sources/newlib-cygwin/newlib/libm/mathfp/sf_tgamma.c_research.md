# Research: sources/newlib-cygwin/newlib/libm/mathfp/sf_tgamma.c

## Purpose
computes the float true gamma function as `expf(lgammaf(x))` with sign and errno handling.

## Important APIs/Data Structures
- Exported/local functions identified in this file: `tgammaf`.

## Control Flow
computes the float true gamma function as `expf(lgammaf(x))` with sign and errno handling.

## Dependencies
- Includes: `math.h`, `errno.h`.
- Calls or references nearby mathfp/libm symbols such as `floorf`, `gammaf_r`.
- Uses `errno` for domain/range reporting.

## Integration Points
- Builds into the `newlib/libm/mathfp` libm variant and supplies either a public math symbol or a private helper used by neighboring wrappers.
- Layers gamma-family compatibility symbols over `lgamma`/`lgammaf` behavior and sign handling.

## Risks
- Numerical risk is concentrated in boundary inputs: NaN/Inf propagation, signed zero, subnormals, argument-reduction limits, errno values, and bit-layout assumptions from fdlibm macros.
- Gamma code is sensitive near poles at nonpositive integers, reflection sign, overflow thresholds, and global versus reentrant sign state.

## Test/Build Signals
- Source size: 51 lines; report generated from this requested file only.
- Build signal is successful compilation into the mathfp libm configuration with `fdlibm.h` and, where present, `zmath.h` available.
- Runtime test signal should cover ordinary values plus NaN, infinities, signed zeros, subnormals, errno paths, and values near approximation-region cutoffs.
