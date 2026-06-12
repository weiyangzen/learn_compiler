# Research: sources/rust/library/compiler-builtins/libm/src/math/cosh.rs

## Purpose

Implements double-precision hyperbolic cosine.

## Important APIs/Data Structures

`cosh(x: f64) -> f64`.

## Control Flow

Uses absolute value, returns 1 with inexact handling for tiny values, uses `expm1` below log(2), `exp` and reciprocal below overflow threshold, and `k_expo2` for huge or NaN inputs.

## Dependencies

Depends on `exp`, `expm1`, and `k_expo2`.

## Integration Points

Public f64 cosh entry and consumer of exponential helpers.

## Risks

Overflow threshold and cancellation below log(2) are the key numerical risks.

## Test/Build Signals

No local tests; compare tiny, moderate, near-overflow, infinity, and NaN cases.
