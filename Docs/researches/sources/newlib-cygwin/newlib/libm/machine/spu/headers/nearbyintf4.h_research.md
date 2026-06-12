# Research: sources/newlib-cygwin/newlib/libm/machine/spu/headers/nearbyintf4.h

## Purpose
This header implements four-lane single-precision vector rounding for `nearbyintf4`. It derives the rounded vector using truncation helpers and conditional half-unit adjustment. The file is 63 lines long and belongs to the SPU machine-specific newlib libm header set.

## Important APIs/Data Structures
Exports `_nearbyintf4`. Important data structures are include guard `_NEARBYINTF4_H_`, SPU-only compilation fence `__SPU__`, float-lane SPU vector values. Includes: `truncf4.h`. The local scan found 1 preprocessor definitions.

Detected callable surface:
- `* vector float _nearbyintf4(vector float x)`

## Control Flow
Control flow uses truncation as a base result, compares the removed fractional portion against half-unit thresholds, conditionally adjusts by one ulp in the sign-aware direction, and selects unchanged values for already integral lanes.

## Dependencies
direct includes `truncf4.h`; compiled in the newlib SPU machine libm header layer; requires `__SPU__` for implementation visibility.

## Integration Points
Integration point is the machine-specific scalar or vector inline path used by newlib math wrappers on SPU. It depends on SPU vector ABI types and is not portable to ordinary C targets.

## Risks
The implementation is tightly coupled to SPU vector intrinsics and IEEE bit layouts; host builds without the expected compiler support will fail or silently change behavior if substituted. Large magnitudes, signed zero, halfway cases, and already-integral inputs are the main behavioral risk points.

## Test/Build Signals
No tests or build scripts are defined in this header. The observable build signal is successful inclusion/compilation with the SPU toolchain and the referenced headers available. Numeric tests should cover negative/positive halves, exact integers, signed zero, very large magnitudes, and the selected rounding semantics.
