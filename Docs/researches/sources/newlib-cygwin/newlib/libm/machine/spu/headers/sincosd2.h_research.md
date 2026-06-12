# Research: sources/newlib-cygwin/newlib/libm/machine/spu/headers/sincosd2.h

## Purpose
This header implements trigonometric `sincosd2` functionality on SPU. The vector implementations depend on shared `cos_sin.h` range reduction/evaluation, while scalar headers promote/extract lane 0. The file is 94 lines long and belongs to the SPU machine-specific newlib libm header set.

## Important APIs/Data Structures
Exports `_sincosd2`. Important data structures are include guard `_SINCOSD2_H_`, SPU-only compilation fence `__SPU__`, double-lane SPU vector values, integer bit masks/shuffle vectors, 64-bit lane masks. Includes: `spu_intrinsics.h`, `cos_sin.h`. The local scan found 1 preprocessor definitions.

Detected callable surface:
- `* void _sincosd2(vector double x, vector double *sx, vector double *cx)`

## Control Flow
Control flow delegates range reduction and sine/cosine polynomial evaluation to shared `cos_sin.h` helpers. `sincos` computes both outputs together; `sin` and `tan` select sine or divide sine by cosine as needed.

## Dependencies
direct includes `spu_intrinsics.h`, `cos_sin.h`; compiled in the newlib SPU machine libm header layer; requires `__SPU__` for implementation visibility.

## Integration Points
Integration point is the SPU vector math family declared in `simdmath.h` and reused by scalar wrappers. Other headers include this file to compose higher-level functions instead of duplicating polynomial or bit-level kernels.

## Risks
The implementation is tightly coupled to SPU vector intrinsics and IEEE bit layouts; host builds without the expected compiler support will fail or silently change behavior if substituted. Accuracy depends on shared range reduction in `cos_sin.h`; large arguments and quadrant boundaries are the main risks.

## Test/Build Signals
No tests or build scripts are defined in this header. The observable build signal is successful inclusion/compilation with the SPU toolchain and the referenced headers available. Runtime tests should compare against libm for small values, range-reduction boundaries, sign symmetry, and large-magnitude behavior.
