# Research: sources/rust/library/compiler-builtins/libm/src/math/hypotf.rs

## Purpose

Implements single-precision hypotenuse with scaling to avoid overflow and underflow.

## Important APIs/Data Structures

`hypotf(x: f32, y: f32) -> f32`.

## Control Flow

Orders absolute-value bit patterns, handles NaN/infinity/zero and large exponent gaps, rescales very large or tiny operands, computes the sum of squares in f64, calls `sqrtf`, and rescales.

## Dependencies

Depends on `sqrtf` and float bit manipulation.

## Integration Points

Public f32 hypot entry.

## Risks

Special-case ordering for NaN/infinity and rescaling thresholds control compatibility.

## Test/Build Signals

No local tests; compare zeros, infinities, NaNs, subnormals, and large exponent-gap cases.
