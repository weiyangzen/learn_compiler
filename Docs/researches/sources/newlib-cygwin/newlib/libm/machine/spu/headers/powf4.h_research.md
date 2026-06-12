# Research: sources/newlib-cygwin/newlib/libm/machine/spu/headers/powf4.h

## Purpose
This header implements `powf4` as a SPU inline power function using the identity `x^y = 2^(y * log2(abs(x)))`, with extra sign handling for negative bases and integer exponents. The file is 121 lines long and belongs to the SPU machine-specific newlib libm header set.

## Important APIs/Data Structures
Exports `_powf4`. Important data structures are include guard `_POWF4_H_`, SPU-only compilation fence `__SPU__`, float-lane SPU vector values, integer bit masks/shuffle vectors. Includes: `spu_intrinsics.h`, `vec_types.h`, `exp2f4.h`, `log2f4.h`. The local scan found 1 preprocessor definitions.

Detected callable surface:
- `* vector float _powf4(vector float x, vector float y)`

## Control Flow
Control flow computes the nonnegative-base result with `exp2(y * log2(abs(x)))`, classifies whether `y` is integral and odd/even by inspecting exponent/mantissa bits, rejects negative non-integral bases with an all-ones error value, restores the sign for odd integer powers, and returns one when `y` is zero.

## Dependencies
direct includes `spu_intrinsics.h`, `vec_types.h`, `exp2f4.h`, `log2f4.h`; compiled in the newlib SPU machine libm header layer; requires `__SPU__` for implementation visibility.

## Integration Points
Integration point is the SPU vector math family declared in `simdmath.h` and reused by scalar wrappers. Other headers include this file to compose higher-level functions instead of duplicating polynomial or bit-level kernels.

## Risks
The implementation is tightly coupled to SPU vector intrinsics and IEEE bit layouts; host builds without the expected compiler support will fail or silently change behavior if substituted. The `exp2(log2())` decomposition inherits log/exp domain and accuracy limits; negative-base handling depends on exact integer classification of `y`.

## Test/Build Signals
No tests or build scripts are defined in this header. The observable build signal is successful inclusion/compilation with the SPU toolchain and the referenced headers available. Runtime tests should cover positive bases, negative bases with odd/even/non-integer exponents, zero exponents, and accuracy against scalar libm on supported domains.
