# Research: sources/newlib-cygwin/newlib/libm/machine/spu/headers/signbitd2.h

## Purpose
This header implements `signbitd2` by extracting the sign bit from double scalar or vector data without changing the numeric payload. The file is 75 lines long and belongs to the SPU machine-specific newlib libm header set.

## Important APIs/Data Structures
Exports `_signbitd2`. Important data structures are include guard `_SIGNBITD2_H_`, SPU-only compilation fence `__SPU__`, double-lane SPU vector values, integer bit masks/shuffle vectors, 64-bit lane masks. Includes: `spu_intrinsics.h`. The local scan found 1 preprocessor definitions.

Detected callable surface:
- `* vector unsigned long long _signbitd2(vector double x)`

## Control Flow
Control flow masks the sign bit from the input representation and returns it as an unsigned scalar or vector lane mask; no arithmetic path is involved.

## Dependencies
direct includes `spu_intrinsics.h`; compiled in the newlib SPU machine libm header layer; requires `__SPU__` for implementation visibility.

## Integration Points
Integration point is the machine-specific scalar or vector inline path used by newlib math wrappers on SPU. It depends on SPU vector ABI types and is not portable to ordinary C targets.

## Risks
The implementation is tightly coupled to SPU vector intrinsics and IEEE bit layouts; host builds without the expected compiler support will fail or silently change behavior if substituted. Risk is low but depends on preserving exact signed-zero and NaN payload sign-bit extraction.

## Test/Build Signals
No tests or build scripts are defined in this header. The observable build signal is successful inclusion/compilation with the SPU toolchain and the referenced headers available. Runtime tests should distinguish positive/negative zero, positive/negative finite values, and NaN sign payloads.
