# Research: sources/newlib-cygwin/newlib/libm/mathfp/sf_ldexp.c

## Purpose
scales a float by powers of two through exponent-bit adjustment, with overflow/underflow detection and a double wrapper.

## Important APIs/Data Structures
- Exported/local functions identified in this file: `ldexpf`, `ldexp`.
- Preprocessor macros/guards visible here include `FLOAT_EXP_OFFS`.

## Control Flow
scales a float by powers of two through exponent-bit adjustment, with overflow/underflow detection and a double wrapper.

## Dependencies
- Includes: `float.h`, `fdlibm.h`, `zmath.h`.
- Calls or references nearby mathfp/libm symbols such as `numtestf`.
- Depends on fdlibm word-manipulation macros for IEEE-754 bit access.
- Uses `errno` for domain/range reporting.

## Integration Points
- Builds into the `newlib/libm/mathfp` libm variant and supplies either a public math symbol or a private helper used by neighboring wrappers.

## Risks
- Numerical risk is concentrated in boundary inputs: NaN/Inf propagation, signed zero, subnormals, argument-reduction limits, errno values, and bit-layout assumptions from fdlibm macros.
- The `_DOUBLE_IS_32BITS` guard means some symbols may be omitted or redirected depending on target configuration.
- Bit-level code is sensitive to word order, exponent constants, signed zero, and subnormal normalization.

## Test/Build Signals
- Source size: 80 lines; report generated from this requested file only.
- Build signal is successful compilation into the mathfp libm configuration with `fdlibm.h` and, where present, `zmath.h` available.
- Runtime test signal should cover ordinary values plus NaN, infinities, signed zeros, subnormals, errno paths, and values near approximation-region cutoffs.
