# Research: sources/newlib-cygwin/newlib/libm/machine/spu/headers/llroundf.h

## Purpose
This header implements scalar conversion from floating point to `long` or `long long` for the `llroundf` operation on SPU. It reconstructs an integer from exponent and mantissa bits and applies the function-specific rounding rule. The file is 88 lines long and belongs to the SPU machine-specific newlib libm header set.

## Important APIs/Data Structures
Exports `_llroundf`. Important data structures are include guard `_LLROUNDF_H_`, float-lane SPU vector values, integer bit masks/shuffle vectors. Includes: `spu_intrinsics.h`, `headers/vec_literal.h`. The local scan found 1 preprocessor definitions.

Detected callable surface:
- `static __inline long long int _llroundf(float x)`

## Control Flow
Control flow promotes the scalar, extracts exponent and mantissa fields, shifts the mantissa into integer position, applies either current-rounding-mode style bias or half-away-from-zero bias depending on the function, then applies two-complement sign correction before extracting the integer.

## Dependencies
direct includes `spu_intrinsics.h`, `headers/vec_literal.h`; compiled in the newlib SPU machine libm header layer.

## Integration Points
Integration point is the machine-specific scalar or vector inline path used by newlib math wrappers on SPU. It depends on SPU vector ABI types and is not portable to ordinary C targets.

## Risks
The implementation is tightly coupled to SPU vector intrinsics and IEEE bit layouts; host builds without the expected compiler support will fail or silently change behavior if substituted. Overflow, NaN, infinities, and rounding-mode expectations are easy to mismatch because conversion is implemented manually from bits.

## Test/Build Signals
No tests or build scripts are defined in this header. The observable build signal is successful inclusion/compilation with the SPU toolchain and the referenced headers available. Numeric tests should cover negative/positive halves, exact integers, signed zero, very large magnitudes, and the selected rounding semantics.
