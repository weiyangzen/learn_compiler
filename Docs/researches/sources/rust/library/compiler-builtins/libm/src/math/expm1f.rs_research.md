# Research: sources/rust/library/compiler-builtins/libm/src/math/expm1f.rs

## Purpose

Implements single-precision `exp(x) - 1` accurately for small x.

## Important APIs/Data Structures

`expm1f(x: f32)` with ln2 split constants and `Q1`, `Q2` coefficients.

## Control Flow

Filters huge/non-finite values, reduces by ln2, evaluates the primary-range correction, and reconstructs scaled results with special cases for k=-1, k=1, and larger shifts.

## Dependencies

Depends on bit-level power construction and `force_eval!`.

## Integration Points

Public f32 expm1 entry used by coshf/asinh-style stable formulas.

## Risks

f32 reconstruction near zero and overflow threshold handling are sensitive.

## Test/Build Signals

No local tests; compare tiny values, moderate values, overflow/underflow, infinities, and NaNs.
