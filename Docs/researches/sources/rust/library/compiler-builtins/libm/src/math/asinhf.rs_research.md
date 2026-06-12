# Research: sources/rust/library/compiler-builtins/libm/src/math/asinhf.rs

## Purpose

Implements single-precision inverse hyperbolic sine.

## Important APIs/Data Structures

`asinhf(x: f32)` and `LN2`.

## Control Flow

Clears the sign, branches by exponent bits, uses log/log1p/sqrt formulations appropriate to magnitude, forces inexact for tiny nonzero values, and reapplies the sign.

## Dependencies

Depends on `logf`, `log1pf`, and `sqrtf`.

## Integration Points

Public f32 asinh entry.

## Risks

Thresholds are f32-specific; using f64 constants or wrong bit boundaries can change ulp behavior.

## Test/Build Signals

No local tests; compare tiny, moderate, huge, infinity, NaN, and sign symmetry cases.
