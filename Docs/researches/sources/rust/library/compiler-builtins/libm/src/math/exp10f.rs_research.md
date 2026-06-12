# Research: sources/rust/library/compiler-builtins/libm/src/math/exp10f.rs

## Purpose

Implements single-precision base-10 exponential.

## Important APIs/Data Structures

`exp10f(x: f32)`, f32/f64 `LN10` constants, and small integer power table `P10`.

## Control Flow

Splits x with `modff`; for small integral parts combines a table with `exp2f`, otherwise computes through double `exp2` and narrows.

## Dependencies

Depends on `exp2`, `exp2f`, `modff`, and i586 `x87_exp10f` dispatch.

## Integration Points

Public f32 exp10 entry.

## Risks

Mixed f32/f64 path selection and table bounds are observable in rounding.

## Test/Build Signals

No local tests; compare integer powers, fractional powers, overflow/underflow, infinities, and NaNs.
