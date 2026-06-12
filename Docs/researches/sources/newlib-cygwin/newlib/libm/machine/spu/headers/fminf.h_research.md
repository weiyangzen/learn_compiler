# Research: sources/newlib-cygwin/newlib/libm/machine/spu/headers/fminf.h

## Purpose

`fminf.h` implements scalar float `_fminf` through a direct vector comparison.

## Important APIs/Data Structures

- Public inline: `float _fminf(float x, float y)`.
- Promotes inputs and selects `y` when `x > y`.

## Control Flow

The function returns the smaller lane according to `spu_cmpgt(vx, vy)` and extracts lane 0.

## Dependencies

It depends on `<spu_intrinsics.h>`.

## Integration Points

This is the scalar float minimum helper for SPU libm.

## Risks

No explicit NaN or signed-zero handling is present. The result follows SPU comparison behavior rather than a portable special-case table.

## Test/Build Signals

Tests should cover ordered inputs, equality, signed zeros, infinities if supported, and target-specific NaN cases.
