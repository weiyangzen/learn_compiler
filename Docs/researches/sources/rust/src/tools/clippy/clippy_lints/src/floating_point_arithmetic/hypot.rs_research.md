# Research: sources/rust/src/tools/clippy/clippy_lints/src/floating_point_arithmetic/hypot.rs

## Purpose
Detects square-rooted sums of squares and suggests `.hypot()` for better numerical accuracy under `IMPRECISE_FLOPS`.

## Important APIs/Data Structures
`detect` returns an optional suggestion string for receivers shaped as `x * x + y * y` or `x.powi(2) + y.powi(2)`. `check` emits the lint for `.sqrt()` receivers that match.

## Control Flow
`detect` examines the receiver of `sqrt`. It uses value equality for repeated multiplication operands, or constant evaluation of `powi` exponents equal to integer two. `check` creates a machine-applicable suggestion if detection succeeds.

## Dependencies
Uses `ConstEvalCtxt`, `eq_expr_value`, `Sugg`, HIR binary/method calls, and shared `IMPRECISE_FLOPS`.

## Integration Points
Called from the dispatcher when a floating-point method call is `sqrt`. Other files (`mul_add.rs`, `powi.rs`) also call `detect` to avoid suggesting `mul_add` inside a hypot candidate.

## Risks
Only addition order and direct square forms are recognized. It does not prove all type details beyond dispatcher receiver checks and expression equality.

## Test/Build Signals
Tests should cover multiplication squares, `powi(2)`, nonmatching exponents, nested/parenthesized receivers, interactions with `mul_add` suppression, and applicability of generated snippets.
