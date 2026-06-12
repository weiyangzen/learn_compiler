# Research: sources/newlib-cygwin/newlib/libm/mathfp/e_scalb.c

## Purpose
scales a floating value by an integral exponent-like operand, rejecting non-integral or out-of-range scale factors before delegating to `scalbn`/`ldexp` style behavior.

## Important APIs/Data Structures
- Exported/local functions identified in this file: `scalb`.

## Control Flow
scales a floating value by an integral exponent-like operand, rejecting non-integral or out-of-range scale factors before delegating to `scalbn`/`ldexp` style behavior.

## Dependencies
- Includes: `fdlibm.h`.

## Integration Points
- Builds into the `newlib/libm/mathfp` libm variant and supplies either a public math symbol or a private helper used by neighboring wrappers.

## Risks
- Numerical risk is concentrated in boundary inputs: NaN/Inf propagation, signed zero, subnormals, argument-reduction limits, errno values, and bit-layout assumptions from fdlibm macros.
- The `_DOUBLE_IS_32BITS` guard means some symbols may be omitted or redirected depending on target configuration.

## Test/Build Signals
- Source size: 55 lines; report generated from this requested file only.
- Build signal is successful compilation into the mathfp libm configuration with `fdlibm.h` and, where present, `zmath.h` available.
- Runtime test signal should cover ordinary values plus NaN, infinities, signed zeros, subnormals, errno paths, and values near approximation-region cutoffs.
