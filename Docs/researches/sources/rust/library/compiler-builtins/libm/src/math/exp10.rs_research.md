# Research: sources/rust/library/compiler-builtins/libm/src/math/exp10.rs

## Purpose

Implements double-precision base-10 exponential.

## Important APIs/Data Structures

`exp10(x: f64)`, `LN10`, and small integer power table `P10`.

## Control Flow

Splits x into fractional and integral parts with `modf`; for small integer parts uses a table and `exp2(LN10*y)`, otherwise falls back to `pow(10, x)`.

## Dependencies

Depends on `exp2`, `modf`, `pow`, and i586 `x87_exp10` dispatch.

## Integration Points

Public f64 exp10 entry.

## Risks

Table indexing is valid only for bounded integral parts; NaN avoidance relies on exponent-bit checks.

## Test/Build Signals

No local tests; reference compare integer powers, fractional powers, large magnitudes, infinities, and NaNs.
