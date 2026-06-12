# Research: sources/rust/library/compiler-builtins/libm/src/math/cos.rs

## Purpose

Implements double-precision cosine.

## Important APIs/Data Structures

`cos(x: f64) -> f64` using `k_cos`, `k_sin`, and `rem_pio2`.

## Control Flow

Returns the kernel cosine for small inputs, handles NaN/infinity as NaN, otherwise reduces by pi/2 and dispatches on `n mod 4` to sine/cosine kernels with signs.

## Dependencies

Depends on trig kernels `k_cos`, `k_sin`, and argument reduction `rem_pio2`.

## Integration Points

Public f64 cosine entry.

## Risks

Argument reduction for large inputs and quadrant sign selection dominate correctness.

## Test/Build Signals

No local tests; trig test suites should cover small, quadrant-boundary, large, infinity, and NaN cases.
