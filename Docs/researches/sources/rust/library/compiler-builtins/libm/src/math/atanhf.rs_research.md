# Research: sources/rust/library/compiler-builtins/libm/src/math/atanhf.rs

## Purpose

Implements single-precision inverse hyperbolic tangent.

## Important APIs/Data Structures

`atanhf(x: f32)` using `log1pf`.

## Control Flow

Clears sign, branches by bit magnitude, uses a stable small formula below 0.5, forces underflow for tiny inputs, uses an overflow-avoiding formula near the boundary, and reapplies sign.

## Dependencies

Depends on `log1pf` and `force_eval!`.

## Integration Points

Public f32 atanh entry.

## Risks

f32 bit thresholds and domain-edge behavior around |x|=1 are the main risks.

## Test/Build Signals

No local tests; compare against reference vectors for tiny, near-one, out-of-domain, and NaN cases.
