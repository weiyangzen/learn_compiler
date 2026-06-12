# Research: sources/newlib-cygwin/newlib/libm/mathfp/er_lgamma.c

## Purpose
double-precision fdlibm logarithmic gamma implementation for `lgamma_r` and `lgamma`, including reflection for negative arguments and sign reporting.

## Important APIs/Data Structures
- Exported/local functions identified in this file: `lgamma`, `lgamma_r`.
- Important tables/constants include `zero`, used for polynomial coefficients, special values, or vector rows.

## Control Flow
The reentrant gamma path handles NaN/Inf/zero/tiny inputs, uses reflection and `sin_pi` for negative arguments, reduces positive x into polynomial regions below 8, applies Stirling-style expansion above 8, then writes the sign through `signgamp`.

## Dependencies
- Includes: `math.h`, `fdlibm.h`.
- Calls or references nearby mathfp/libm symbols such as `cos`, `exp`, `fabs`, `floor`, `gamma`, `gamma_r`, `gammaf`, `gammaf_r`, `lgammaf`, `lgammaf_r`, `log`, `sin`.
- Depends on fdlibm word-manipulation macros for IEEE-754 bit access.
- Uses `errno` for domain/range reporting.
- Integrates with newlib reentrancy state through `_REENT_SIGNGAM(_REENT)`.

## Integration Points
- Builds into the `newlib/libm/mathfp` libm variant and supplies either a public math symbol or a private helper used by neighboring wrappers.

## Risks
- Numerical risk is concentrated in boundary inputs: NaN/Inf propagation, signed zero, subnormals, argument-reduction limits, errno values, and bit-layout assumptions from fdlibm macros.
- Gamma code is sensitive near poles at nonpositive integers, reflection sign, overflow thresholds, and global versus reentrant sign state.

## Test/Build Signals
- Source size: 405 lines; report generated from this requested file only.
- Build signal is successful compilation into the mathfp libm configuration with `fdlibm.h` and, where present, `zmath.h` available.
- Runtime test signal should cover ordinary values plus NaN, infinities, signed zeros, subnormals, errno paths, and values near approximation-region cutoffs.
