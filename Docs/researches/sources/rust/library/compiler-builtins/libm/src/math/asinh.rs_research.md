# Research: sources/rust/library/compiler-builtins/libm/src/math/asinh.rs

## Purpose

Implements double-precision inverse hyperbolic sine.

## Important APIs/Data Structures

`asinh(x: f64)` and constant `LN2`.

## Control Flow

Takes absolute value and sign, chooses formulas by exponent range: log(x)+ln2 for huge values, stable log form for >=2, `log1p` form for moderate values, and forced inexact for tiny nonzero inputs.

## Dependencies

Depends on `log`, `log1p`, and `sqrt`.

## Integration Points

Public f64 asinh entry; paired with `asinhf` for f32.

## Risks

Formula thresholds protect overflow/cancellation; changing them can lose accuracy or miss inexact behavior.

## Test/Build Signals

No local tests; useful signals are reference comparisons across tiny, moderate, huge, infinity, and NaN inputs.
