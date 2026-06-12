# Research: sources/newlib-cygwin/newlib/libm/machine/spu/headers/nearbyint.h

## Purpose
This header implements scalar floating-point rounding for `nearbyint` on SPU. It uses bit masks and SPU conversion instructions to round lane 0 while preserving the scalar ABI. The file is 65 lines long and belongs to the SPU machine-specific newlib libm header set.

## Important APIs/Data Structures
Exports `_nearbyint`. Important data structures are include guard `_NEARBYINT_H_`, double-lane SPU vector values, integer bit masks/shuffle vectors, 64-bit lane masks. Includes: `spu_intrinsics.h`, `headers/vec_literal.h`. The local scan found 1 preprocessor definitions.

Detected callable surface:
- `static __inline double _nearbyint(double x)`

## Control Flow
Control flow promotes the scalar into a vector lane, constructs masks from exponent/sign bits, adds the needed rounding bias, clears fractional bits, handles large/integer/zero cases, and extracts the final scalar result.

## Dependencies
direct includes `spu_intrinsics.h`, `headers/vec_literal.h`; compiled in the newlib SPU machine libm header layer.

## Integration Points
Integration point is the machine-specific scalar or vector inline path used by newlib math wrappers on SPU. It depends on SPU vector ABI types and is not portable to ordinary C targets.

## Risks
The implementation is tightly coupled to SPU vector intrinsics and IEEE bit layouts; host builds without the expected compiler support will fail or silently change behavior if substituted. Large magnitudes, signed zero, halfway cases, and already-integral inputs are the main behavioral risk points.

## Test/Build Signals
No tests or build scripts are defined in this header. The observable build signal is successful inclusion/compilation with the SPU toolchain and the referenced headers available. Numeric tests should cover negative/positive halves, exact integers, signed zero, very large magnitudes, and the selected rounding semantics.
