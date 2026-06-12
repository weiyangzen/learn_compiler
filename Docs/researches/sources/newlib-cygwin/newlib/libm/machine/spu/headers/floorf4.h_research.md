# Research: sources/newlib-cygwin/newlib/libm/machine/spu/headers/floorf4.h

## Purpose

`floorf4.h` implements `_floorf4`, the four-lane vector float floor helper for SPU math kernels.

## Important APIs/Data Structures

- Public inline: `vector float _floorf4(vector float value)`.
- Uses vector exponent extraction, fractional masks, addend computation, insertion of `-1.0f`, and sign-bit preservation.
- Comments describe full-range behavior: NaNs remain NaNs and denorms produce zero.

## Control Flow

The function computes per-lane sign and exponent, derives a mask for fractional bits, determines the addend needed for negative non-integers, inserts `-1.0f` for magnitudes below one, combines the masked input and addend, and restores the original sign bit to preserve `-0`.

## Dependencies

It depends on `<spu_intrinsics.h>` and is guarded by `__SPU__`.

## Integration Points

`expf4.h` includes this header for range reduction. It can also serve any vector float floor caller in the SPU libm layer.

## Risks

The algorithm is entirely bit-mask based and assumes SPU float format. Preserving sign only at the end is important for `-0`; changing that order risks observable differences.

## Test/Build Signals

Runtime tests should cover mixed lanes, positive and negative fractions, values in `(-1,0)`, signed zero, denorms, NaNs, and large already-integral values.
