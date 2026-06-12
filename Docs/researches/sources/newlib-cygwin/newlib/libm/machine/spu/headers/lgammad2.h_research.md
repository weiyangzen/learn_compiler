# Research: sources/newlib-cygwin/newlib/libm/machine/spu/headers/lgammad2.h

## Purpose
This header implements logarithmic gamma for `lgammad2` on SPU. It combines range-specific polynomial/rational approximations, reflection for negative values, and logarithm/sine/reciprocal helpers. The file is 319 lines long and belongs to the SPU machine-specific newlib libm header set.

## Important APIs/Data Structures
Exports `_lgammad2`. Important data structures are include guard `_LGAMMAD2_H_`, SPU-only compilation fence `__SPU__`, double-lane SPU vector values, float-lane SPU vector values, integer bit masks/shuffle vectors, 64-bit lane masks. Includes: `spu_intrinsics.h`, `divd2.h`, `recipd2.h`, `logd2.h`, `sind2.h`, `truncd2.h`. The local scan found 44 preprocessor definitions.

Detected callable surface:
- `* vector double _lgammad2(vector double x) - Natural Log of Gamma Function`

## Control Flow
Control flow partitions the input range using masks, evaluates per-range polynomial or rational coefficients, applies recurrence/reflection logic for negative or small arguments, uses `log`, `sin`, `trunc`, reciprocal and division helpers, and selects final lanes by range masks.

## Dependencies
direct includes `spu_intrinsics.h`, `divd2.h`, `recipd2.h`, `logd2.h`, `sind2.h`, `truncd2.h`; compiled in the newlib SPU machine libm header layer; requires `__SPU__` for implementation visibility.

## Integration Points
Integration point is the SPU vector math family declared in `simdmath.h` and reused by scalar wrappers. Other headers include this file to compose higher-level functions instead of duplicating polynomial or bit-level kernels.

## Risks
The implementation is tightly coupled to SPU vector intrinsics and IEEE bit layouts; host builds without the expected compiler support will fail or silently change behavior if substituted. Multiple range tables and reflection logic make boundary errors likely near poles, small positives, negative integers, and range cutovers.

## Test/Build Signals
No tests or build scripts are defined in this header. The observable build signal is successful inclusion/compilation with the SPU toolchain and the referenced headers available. Runtime tests should cover range cutovers, positive integers/halves, near poles, negative non-integers, and large values where Stirling-style paths are selected.
