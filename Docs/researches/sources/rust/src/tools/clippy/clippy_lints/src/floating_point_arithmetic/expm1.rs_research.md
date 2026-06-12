# Research: sources/rust/src/tools/clippy/clippy_lints/src/floating_point_arithmetic/expm1.rs

## Purpose
Detects `x.exp() - 1.0` patterns and suggests `x.exp_m1()` under `IMPRECISE_FLOPS`.

## Important APIs/Data Structures
The file exposes `pub(super) fn check`. It uses `ConstEvalCtxt` to prove the right-hand operand is exactly `1.0` as `f32` or `f64`.

## Control Flow
`check` matches a subtraction binary expression. It requires the left side to be a no-argument `exp` method call returning a floating-point type, the right side to evaluate to one, and the receiver to be floating point. It then emits a suggestion on the full expression span.

## Dependencies
Uses Clippy diagnostics, `Sugg`, rustc HIR binary/method call structures, constant evaluation, and the shared `IMPRECISE_FLOPS` lint.

## Integration Points
Called from the floating-point dispatcher for non-method expressions when not in no-std and not in const context.

## Risks
Only the exact `exp() - 1` form is handled; comments note broader `x.exp() - y` cases are intentionally not implemented.

## Test/Build Signals
Tests should include `f32` and `f64`, integer one versus float one evaluation, non-floating receivers, reversed operands, values other than one, and expression snippets requiring parentheses.
