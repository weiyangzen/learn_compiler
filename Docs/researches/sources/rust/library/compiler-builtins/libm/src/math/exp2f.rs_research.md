# Research: sources/rust/library/compiler-builtins/libm/src/math/exp2f.rs

## Purpose

Implements single-precision base-2 exponential using a 16-entry table and double intermediates.

## Important APIs/Data Structures

`exp2f(x: f32)`, `EXP2FT`, polynomial coefficients, and table size 16.

## Control Flow

Filters exceptional cases, reduces x using a bias trick into integer scale and table index, evaluates a degree-4 polynomial in f64, and scales before narrowing to f32.

## Dependencies

Depends on i586 `x87_exp2f` dispatch and local table constants.

## Integration Points

Public f32 exp2 entry and dependency of exp10f.

## Risks

Reduction arithmetic and threshold handling determine overflow/underflow and exact small-input behavior.

## Test/Build Signals

No local tests; compare against reference vectors around +/-126, tiny inputs, integers, and NaNs.
