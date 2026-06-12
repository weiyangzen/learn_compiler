# Research: sources/newlib-cygwin/newlib/libm/machine/spu/headers/log1pf4.h

## Purpose
This header implements vector `log(1+x)` for `log1pf4`. It preserves precision near zero with a rational approximation and falls back to ordinary log outside the tuned interval. The file is 113 lines long and belongs to the SPU machine-specific newlib libm header set.

## Important APIs/Data Structures
Exports `_log1pf4`. Important data structures are include guard `_LOG1PF4_H_`, SPU-only compilation fence `__SPU__`, float-lane SPU vector values, integer bit masks/shuffle vectors. Includes: `spu_intrinsics.h`, `simdmath.h`, `logf4.h`, `divf4.h`. The local scan found 11 preprocessor definitions.

Detected callable surface:
- `* vector float _log1pf4(vector float x)`

## Control Flow
Control flow builds a mask for values inside the small interval, computes ordinary `log(1+x)` for the fallback path, evaluates numerator and denominator polynomials for the rational approximation, divides them, and selects the rational or fallback result lane-wise.

## Dependencies
direct includes `spu_intrinsics.h`, `simdmath.h`, `logf4.h`, `divf4.h`; compiled in the newlib SPU machine libm header layer; requires `__SPU__` for implementation visibility.

## Integration Points
Integration point is the SPU vector math family declared in `simdmath.h` and reused by scalar wrappers. Other headers include this file to compose higher-level functions instead of duplicating polynomial or bit-level kernels.

## Risks
The implementation is tightly coupled to SPU vector intrinsics and IEEE bit layouts; host builds without the expected compiler support will fail or silently change behavior if substituted. The interval switch around 0.35 is a precision-sensitive boundary; both rational and fallback paths need coverage near zero and near `x = -1`.

## Test/Build Signals
No tests or build scripts are defined in this header. The observable build signal is successful inclusion/compilation with the SPU toolchain and the referenced headers available. Numeric tests should include nominal positive inputs, domain failures, zero, denormal-scale values where supported, and polynomial/range-switch boundaries.
