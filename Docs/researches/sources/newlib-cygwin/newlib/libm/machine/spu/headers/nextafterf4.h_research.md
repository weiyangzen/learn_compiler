# Research: sources/newlib-cygwin/newlib/libm/machine/spu/headers/nextafterf4.h

## Purpose
This header implements `nextafterf4`, stepping a scalar or vector floating-point value by one representable unit toward a target value. The file is 109 lines long and belongs to the SPU machine-specific newlib libm header set.

## Important APIs/Data Structures
Exports `_nextafterf4`. Important data structures are include guard `_NEXTAFTERF4_H_`, SPU-only compilation fence `__SPU__`, float-lane SPU vector values, integer bit masks/shuffle vectors. Includes: `spu_intrinsics.h`. The local scan found 1 preprocessor definitions.

Detected callable surface:
- `* vector float _nextafterf4(vector float x, vector float y)`

## Control Flow
Control flow compares `x` with `y`, normalizes signed zero, reinterprets the source bits as signed integers, chooses plus or minus one representable unit, adds it with carry handling for double lanes, fixes the zero-to-min-subnormal direction, and returns `y` when inputs compare equal.

## Dependencies
direct includes `spu_intrinsics.h`; compiled in the newlib SPU machine libm header layer; requires `__SPU__` for implementation visibility.

## Integration Points
Integration point is the SPU vector math family declared in `simdmath.h` and reused by scalar wrappers. Other headers include this file to compose higher-level functions instead of duplicating polynomial or bit-level kernels.

## Risks
The implementation is tightly coupled to SPU vector intrinsics and IEEE bit layouts; host builds without the expected compiler support will fail or silently change behavior if substituted. The integer reinterpretation path has explicit unsupported or undefined corners for SPU single-precision infinities/NaNs and largest finite values toward infinity.

## Test/Build Signals
No tests or build scripts are defined in this header. The observable build signal is successful inclusion/compilation with the SPU toolchain and the referenced headers available. Runtime tests should cover equality, signed zero, stepping across zero, adjacent normal/subnormal values, and documented unsupported infinity/NaN cases.
