# Research: sources/newlib-cygwin/newlib/libm/machine/spu/headers/fdimf.h

## Purpose

`fdimf.h` implements scalar float `_fdimf`, returning the positive difference using vector compare and mask operations.

## Important APIs/Data Structures

- Public inline: `float _fdimf(float x, float y)`.
- Promotes both inputs to `vec_float4`.
- Uses `spu_cmpgt(vx, vy)` to keep only positive differences.

## Control Flow

The function promotes `x` and `y`, subtracts, ANDs the difference with the `x > y` mask, and extracts lane 0.

## Dependencies

It depends on `<spu_intrinsics.h>`.

## Integration Points

This is a compact scalar helper for SPU float positive-difference operations.

## Risks

The comparison-mask implementation does not explicitly account for NaNs or all C99 edge cases. Single-precision SPU NaN support is limited elsewhere in these headers.

## Test/Build Signals

Runtime tests should cover greater/equal/less inputs, mixed signs, signed zero, and any target-specific NaN behavior.
