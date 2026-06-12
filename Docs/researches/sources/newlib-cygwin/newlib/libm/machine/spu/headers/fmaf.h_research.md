# Research: sources/newlib-cygwin/newlib/libm/machine/spu/headers/fmaf.h

## Purpose

`fmaf.h` implements scalar float `_fmaf` as a direct SPU vector multiply-add on promoted scalar lanes.

## Important APIs/Data Structures

- Public inline: `float _fmaf(float x, float y, float z)`.
- Uses `spu_promote` for each argument and `spu_madd` for the computation.

## Control Flow

The function promotes the three floats, performs one vector multiply-add, and extracts lane 0.

## Dependencies

It depends on `<spu_intrinsics.h>`.

## Integration Points

This is the scalar float fused multiply-add helper in the SPU libm header set.

## Risks

The exact rounding and exception behavior is target-intrinsic behavior. The header does not emulate IEEE special-case handling separately.

## Test/Build Signals

Tests should include ordinary products, cancellation-sensitive fused cases, overflow/underflow edges, and special values supported by SPU single precision.
