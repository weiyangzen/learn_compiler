# Research: sources/newlib-cygwin/newlib/libm/mathfp/s_tgamma.c

## Purpose
computes the true gamma function as `exp(lgamma(x))` with sign and errno handling layered over logarithmic gamma.

## Important APIs/Data Structures
- Exported/local functions identified in this file: `tgamma`.

## Control Flow
computes the true gamma function as `exp(lgamma(x))` with sign and errno handling layered over logarithmic gamma.

## Dependencies
- Includes: `math.h`, `errno.h`.
- Calls or references nearby mathfp/libm symbols such as `floor`, `gamma`, `gamma_r`.
- Uses `errno` for domain/range reporting.

## Integration Points
- Builds into the `newlib/libm/mathfp` libm variant and supplies either a public math symbol or a private helper used by neighboring wrappers.
- Layers gamma-family compatibility symbols over `lgamma`/`lgammaf` behavior and sign handling.

## Risks
- Numerical risk is concentrated in boundary inputs: NaN/Inf propagation, signed zero, subnormals, argument-reduction limits, errno values, and bit-layout assumptions from fdlibm macros.
- Gamma code is sensitive near poles at nonpositive integers, reflection sign, overflow thresholds, and global versus reentrant sign state.

## Test/Build Signals
- Source size: 53 lines; report generated from this requested file only.
- Build signal is successful compilation into the mathfp libm configuration with `fdlibm.h` and, where present, `zmath.h` available.
- Runtime test signal should cover ordinary values plus NaN, infinities, signed zeros, subnormals, errno paths, and values near approximation-region cutoffs.
