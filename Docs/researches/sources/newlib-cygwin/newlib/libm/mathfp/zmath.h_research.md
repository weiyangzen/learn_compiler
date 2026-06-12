# Research: sources/newlib-cygwin/newlib/libm/mathfp/zmath.h

## Purpose
private mathfp header that defines shared classification constants, numeric constants, special-value unions, and prototypes for the Cody/Waite helper routines.

## Important APIs/Data Structures
- Preprocessor macros/guards visible here include `__ZMATH_H`, `NUM`, `NAN`, `INF`, `__PI`, `__SQRT_HALF`, `__PI_OVER_TWO`.
- The header declares `udouble` and `ufloat` unions plus `NUM`, `NAN`, and `INF` classifier values shared across mathfp helpers.

## Control Flow
There is no runtime control flow; the header centralizes constants, extern declarations, and prototypes so the implementation files compile against the same private ABI.

## Dependencies
- Includes: `errno.h`.
- Calls or references nearby mathfp/libm symbols such as `asine`, `asinef`, `atangent`, `atangentf`, `logarithm`, `logarithmf`, `numtest`, `numtestf`, `sine`, `sinef`, `sineh`, `sinehf`.
- Uses `errno` for domain/range reporting.

## Integration Points
- Its integration point is the libm symbol table plus private constants/prototypes from `zmath.h` and `fdlibm.h`.

## Risks
- Numerical risk is concentrated in boundary inputs: NaN/Inf propagation, signed zero, subnormals, argument-reduction limits, errno values, and bit-layout assumptions from fdlibm macros.

## Test/Build Signals
- Source size: 55 lines; report generated from this requested file only.
- Build signal is successful compilation into the mathfp libm configuration with `fdlibm.h` and, where present, `zmath.h` available.
- Runtime test signal should cover ordinary values plus NaN, infinities, signed zeros, subnormals, errno paths, and values near approximation-region cutoffs.
