# Research: sources/rust/library/compiler-builtins/libm/src/math/expf.rs

## Purpose

Implements single-precision natural exponential.

## Important APIs/Data Structures

`expf(x: f32)` with split ln2 constants and polynomial coefficients `P1`, `P2`.

## Control Flow

Handles NaN/overflow/underflow, reduces to `k*ln2 + r`, evaluates the primary-range rational approximation, and scales with `scalbnf`.

## Dependencies

Depends on `scalbnf` and i586 `x87_expf` dispatch.

## Integration Points

Public f32 exp entry; used by coshf and erff.

## Risks

Thresholds and forced underflow/inexact behavior are f32-specific and sensitive.

## Test/Build Signals

No local tests; compare overflow boundary, underflow boundary, tiny values, infinities, and NaNs.
