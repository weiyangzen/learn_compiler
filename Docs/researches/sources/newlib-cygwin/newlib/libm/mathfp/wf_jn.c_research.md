# Research: sources/newlib-cygwin/newlib/libm/mathfp/wf_jn.c

## Purpose
float Bessel wrapper layer for `j0f`, `j1f`, `jnf`, `y0f`, `y1f`, and `ynf`, with recurrence for integer order functions and errno behavior.

## Important APIs/Data Structures
- Exported/local functions identified in this file: `jn`, `yn`.
- Important tables/constants include `inf`, used for polynomial coefficients, special values, or vector rows.
- Preprocessor macros/guards visible here include `HUGE_VAL`.

## Control Flow
The file follows a direct libm implementation flow: classify edge cases, reduce the argument when needed, evaluate a polynomial/rational or bit-level core, restore sign/quadrant, and return the libm result.

## Dependencies
- Includes: `fdlibm.h`, `errno.h`.
- Calls or references nearby mathfp/libm symbols such as `fabsf`, `jnf`, `ynf`.
- Depends on fdlibm word-manipulation macros for IEEE-754 bit access.
- Uses `errno` for domain/range reporting.

## Integration Points
- Builds into the `newlib/libm/mathfp` libm variant and supplies either a public math symbol or a private helper used by neighboring wrappers.
- Connects base-order Bessel implementations (`j0`/`j1`/`y0`/`y1`) with integer-order APIs (`jn`/`yn`) through recurrence.

## Risks
- Numerical risk is concentrated in boundary inputs: NaN/Inf propagation, signed zero, subnormals, argument-reduction limits, errno values, and bit-layout assumptions from fdlibm macros.
- The `_DOUBLE_IS_32BITS` guard means some symbols may be omitted or redirected depending on target configuration.
- Bessel code is sensitive around roots, recurrence direction, cancellation in sin/cos combinations, and x<=0 behavior for Y functions.

## Test/Build Signals
- Source size: 97 lines; report generated from this requested file only.
- Build signal is successful compilation into the mathfp libm configuration with `fdlibm.h` and, where present, `zmath.h` available.
- Runtime test signal should cover ordinary values plus NaN, infinities, signed zeros, subnormals, errno paths, and values near approximation-region cutoffs.
