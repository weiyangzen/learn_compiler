# Research: sources/newlib-cygwin/newlib/libm/machine/spu/headers/scalbnf.h

## Purpose
This header implements `scalbnf`, computing `x * 2^n` for scalar or vector SPU data by synthesizing floating-point exponent factors and multiplying through them. The file is 78 lines long and belongs to the SPU machine-specific newlib libm header set.

## Important APIs/Data Structures
Exports `_scalbnf`. Important data structures are include guard `_SCALBNF_H_`, float-lane SPU vector values, integer bit masks/shuffle vectors. Includes: `spu_intrinsics.h`, `headers/vec_literal.h`. The local scan found 1 preprocessor definitions.

Detected callable surface:
- `static __inline float _scalbnf(float x, int exp)`

## Control Flow
Control flow clamps the requested exponent into a safe range, splits it into two smaller exponent factors, materializes those factors by shifting biased exponent fields, and multiplies the input by both factors. Vector float handles the same operation lane-wise.

## Dependencies
direct includes `spu_intrinsics.h`, `headers/vec_literal.h`; compiled in the newlib SPU machine libm header layer.

## Integration Points
Integration point is the SPU vector math family declared in `simdmath.h` and reused by scalar wrappers. Other headers include this file to compose higher-level functions instead of duplicating polynomial or bit-level kernels.

## Risks
The implementation is tightly coupled to SPU vector intrinsics and IEEE bit layouts; host builds without the expected compiler support will fail or silently change behavior if substituted. Exponent clamping hides overflow/underflow details; denorm and extreme exponent behavior need target verification.

## Test/Build Signals
No tests or build scripts are defined in this header. The observable build signal is successful inclusion/compilation with the SPU toolchain and the referenced headers available. Runtime tests should cover exponent clamp limits, normal results, underflow, overflow, and denorm generation.
