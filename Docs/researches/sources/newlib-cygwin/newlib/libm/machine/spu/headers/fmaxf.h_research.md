# Research: sources/newlib-cygwin/newlib/libm/machine/spu/headers/fmaxf.h

## Purpose

`fmaxf.h` implements scalar float `_fmaxf` with a direct vector comparison.

## Important APIs/Data Structures

- Public inline: `float _fmaxf(float x, float y)`.
- Promotes `x` and `y` to `vec_float4`.
- Uses `spu_sel(vx, vy, spu_cmpgt(vy, vx))`.

## Control Flow

The function returns `y` when `y > x`; otherwise it returns `x`.

## Dependencies

It depends on `<spu_intrinsics.h>`.

## Integration Points

This is the scalar float maximum helper for SPU libm.

## Risks

There is no explicit NaN or signed-zero policy in the code. Behavior follows SPU float comparison semantics, which may differ from generic C99 `fmaxf` where NaNs are involved.

## Test/Build Signals

Runtime tests should cover ordered values, equal values, signed zeros, infinities if supported, and target-specific NaN behavior.
