# Research: sources/rust/library/compiler-builtins/libm/src/math/cbrtf.rs

## Purpose

Implements single-precision cube root using the FreeBSD/Sun algorithm.

## Important APIs/Data Structures

`cbrtf(x: f32) -> f32`, constants `B1` and `B2`.

## Control Flow

Handles NaN/infinity and zero/subnormal inputs, builds a rough cube-root from exponent bits, then performs two Newton iterations in f64 before narrowing to f32.

## Dependencies

Depends only on raw float bit operations and f64 intermediate arithmetic.

## Integration Points

Public f32 cube-root entry.

## Risks

Subnormal scaling and the exponent-bias constants must match f32 format; final rounding assumes round-to-nearest.

## Test/Build Signals

No local tests; compare against reference vectors for zeros, subnormals, negative values, infinities, and NaNs.
