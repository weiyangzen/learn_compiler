# Research: sources/newlib-cygwin/newlib/libm/machine/spu/headers/recipd2.h

## Purpose
This header implements reciprocal approximation/refinement for `recipd2` on SPU. It starts from the SPU reciprocal estimate and improves the result with Newton-Raphson iterations. The file is 169 lines long and belongs to the SPU machine-specific newlib libm header set.

## Important APIs/Data Structures
Exports `_recipd2`. Important data structures are include guard `_RECIPD2_H_`, SPU-only compilation fence `__SPU__`, double-lane SPU vector values, float-lane SPU vector values, integer bit masks/shuffle vectors, 64-bit lane masks. Includes: `spu_intrinsics.h`. The local scan found 1 preprocessor definitions.

Detected callable surface:
- `* vector double _recipd2(vector double value)`

## Control Flow
Control flow detects zero, infinity, and denormal cases, scales the input into a range suitable for the single-precision reciprocal estimate, performs one single-precision and then double-precision Newton-Raphson refinements, rescales the result, and selects special-case outputs. `__SPU_EDP__` uses a different special-value path.

## Dependencies
direct includes `spu_intrinsics.h`; compiled in the newlib SPU machine libm header layer; requires `__SPU__` for implementation visibility.

## Integration Points
Integration point is the SPU vector math family declared in `simdmath.h` and reused by scalar wrappers. Other headers include this file to compose higher-level functions instead of duplicating polynomial or bit-level kernels.

## Risks
The implementation is tightly coupled to SPU vector intrinsics and IEEE bit layouts; host builds without the expected compiler support will fail or silently change behavior if substituted. Accuracy and special-value behavior depend on Newton-Raphson iteration count, denormal scaling, and whether `__SPU_EDP__` is active.

## Test/Build Signals
No tests or build scripts are defined in this header. The observable build signal is successful inclusion/compilation with the SPU toolchain and the referenced headers available. Runtime tests should compare reciprocal accuracy after refinement and exercise zero, infinity, denormal, sign, and `__SPU_EDP__` build variants.
