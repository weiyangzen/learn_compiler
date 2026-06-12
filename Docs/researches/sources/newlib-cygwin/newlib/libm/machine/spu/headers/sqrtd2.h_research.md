# Research: sources/newlib-cygwin/newlib/libm/machine/spu/headers/sqrtd2.h

## Purpose
This header implements square root for `sqrtd2` on SPU. Vector versions combine a reciprocal-square-root estimate with Newton-Raphson refinement; scalar wrappers add domain checking or lane extraction. The file is 151 lines long and belongs to the SPU machine-specific newlib libm header set.

## Important APIs/Data Structures
Exports `_sqrtd2`. Important data structures are include guard `_SQRTD2_H_`, SPU-only compilation fence `__SPU__`, double-lane SPU vector values, float-lane SPU vector values, integer bit masks/shuffle vectors, 64-bit lane masks. Includes: `spu_intrinsics.h`. The local scan found 1 preprocessor definitions.

Detected callable surface:
- `* vector double _sqrtd2(vector double in)`

## Control Flow
Control flow normalizes denormal input when needed, reduces the argument into a stable exponent range, obtains a reciprocal-square-root estimate, refines square root and half-reciprocal values through Newton-Raphson steps, rebiases the exponent, then selects unchanged outputs for zero, infinity, and NaN while mapping negative inputs to NaN-like results.

## Dependencies
direct includes `spu_intrinsics.h`; compiled in the newlib SPU machine libm header layer; requires `__SPU__` for implementation visibility.

## Integration Points
Integration point is the SPU vector math family declared in `simdmath.h` and reused by scalar wrappers. Other headers include this file to compose higher-level functions instead of duplicating polynomial or bit-level kernels.

## Risks
The implementation is tightly coupled to SPU vector intrinsics and IEEE bit layouts; host builds without the expected compiler support will fail or silently change behavior if substituted. Negative, denormal, zero, infinity, and NaN inputs require target validation because special handling is built from bit masks.

## Test/Build Signals
No tests or build scripts are defined in this header. The observable build signal is successful inclusion/compilation with the SPU toolchain and the referenced headers available. Runtime tests should cover exact squares, denormals, negative inputs, signed zero, infinity, NaN, and accuracy over exponent ranges.
