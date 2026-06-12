# Research: sources/newlib-cygwin/newlib/libm/mathfp/s_acos.c

## Purpose
public mathfp wrapper for `acos` that delegates to `asine(x, 1)`.

## Important APIs/Data Structures
- Exported/local functions identified in this file: `acos`.

## Control Flow
The function has a thin wrapper flow: include `fdlibm.h`/`zmath.h`, optionally compile around `_DOUBLE_IS_32BITS`, pass arguments into `asine(x, 1)`, and return the helper result without owning the approximation itself.

## Dependencies
- Includes: `math.h`, `fdlibm.h`, `zmath.h`.
- Calls or references nearby mathfp/libm symbols such as `acosf`, `asine`.
- Uses `errno` for domain/range reporting.

## Integration Points
- Builds into the `newlib/libm/mathfp` libm variant and supplies either a public math symbol or a private helper used by neighboring wrappers.
- Relies on the shared helper declared in `zmath.h`, so changes here affect symbol plumbing more than numeric approximation quality.

## Risks
- Numerical risk is concentrated in boundary inputs: NaN/Inf propagation, signed zero, subnormals, argument-reduction limits, errno values, and bit-layout assumptions from fdlibm macros.
- The `_DOUBLE_IS_32BITS` guard means some symbols may be omitted or redirected depending on target configuration.

## Test/Build Signals
- Source size: 80 lines; report generated from this requested file only.
- Build signal is successful compilation into the mathfp libm configuration with `fdlibm.h` and, where present, `zmath.h` available.
- Runtime test signal should cover ordinary values plus NaN, infinities, signed zeros, subnormals, errno paths, and values near approximation-region cutoffs.
- The listed `acos_vec.c` and `acosf_vec.c` files directly exercise arccosine behavior for double and float-compatible paths.
