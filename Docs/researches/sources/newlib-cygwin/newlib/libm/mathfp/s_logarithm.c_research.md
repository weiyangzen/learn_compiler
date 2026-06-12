# Research: sources/newlib-cygwin/newlib/libm/mathfp/s_logarithm.c

## Purpose
shared double Cody/Waite logarithm helper `logarithm`, selected for natural log or base-10 log by a flag.

## Important APIs/Data Structures
- Exported/local functions identified in this file: `logarithm`.
- Important tables/constants include `a`, `b`, `C1`, `C2`, `C3`, used for polynomial coefficients, special values, or vector rows.

## Control Flow
The helper rejects zero/negative/special inputs, decomposes `x` with `frexp`, normalizes around sqrt(1/2), evaluates a rational approximation for log, applies exponent correction, and optionally scales to base 10.

## Dependencies
- Includes: `math.h`, `fdlibm.h`, `zmath.h`.
- Calls or references nearby mathfp/libm symbols such as `frexp`, `log`, `log10`, `log10f`, `logf`.
- Uses `errno` for domain/range reporting.

## Integration Points
- Builds into the `newlib/libm/mathfp` libm variant and supplies either a public math symbol or a private helper used by neighboring wrappers.
- Called by public wrapper files in the same directory; its ABI is declared in `zmath.h`.

## Risks
- Numerical risk is concentrated in boundary inputs: NaN/Inf propagation, signed zero, subnormals, argument-reduction limits, errno values, and bit-layout assumptions from fdlibm macros.
- The `_DOUBLE_IS_32BITS` guard means some symbols may be omitted or redirected depending on target configuration.

## Test/Build Signals
- Source size: 132 lines; report generated from this requested file only.
- Build signal is successful compilation into the mathfp libm configuration with `fdlibm.h` and, where present, `zmath.h` available.
- Runtime test signal should cover ordinary values plus NaN, infinities, signed zeros, subnormals, errno paths, and values near approximation-region cutoffs.
