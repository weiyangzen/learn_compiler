# Research: sources/rust/library/compiler-builtins/libm/src/math/coshf.rs

## Purpose

Implements single-precision hyperbolic cosine.

## Important APIs/Data Structures

`coshf(x: f32) -> f32`.

## Control Flow

Takes absolute value, returns 1 for tiny inputs with forced inexact, uses `expm1f` below log(2), `expf` and reciprocal below float overflow, and `k_expo2f` for huge or NaN inputs.

## Dependencies

Depends on `expf`, `expm1f`, and `k_expo2f`.

## Integration Points

Public f32 cosh entry.

## Risks

f32 overflow limits and tiny-input inexact behavior must match libm expectations.

## Test/Build Signals

No local tests; compare tiny, moderate, near-overflow, infinity, and NaN cases.
