# Research: sources/rust-clippy/clippy_lints/src/zero_div_zero.rs

## Purpose

`zero_div_zero.rs` implements the `ZERO_DIVIDED_BY_ZERO` complexity lint. It warns when code uses `0.0 / 0.0` to produce NaN instead of the clearer `f32::NAN` or `f64::NAN`.

## Important APIs and Data Structures

- `ZeroDiv` is a `LateLintPass`.
- The detector matches binary division expressions.
- `ConstEvalCtxt` evaluates both operands in the local span context.
- `Constant::F32` and `Constant::F64` distinguish precision for help text.

## Control Flow

`check_expr()` looks for division expressions, constant-evaluates both operands, and checks that both are floating zero constants. It selects `f64` if either side is `f64`, otherwise `f32`, and emits a help diagnostic recommending the corresponding `NAN` constant.

## Dependencies

The lint depends on Clippy constant evaluation, HIR binary expression structures, rustc `BinOpKind`, and diagnostic helpers.

## Integration Points

It runs after type checking and constant evaluation are available. It reports a help-only diagnostic rather than an automatic rewrite.

## Risks

Constant evaluation for floats is limited, so expressions equivalent to zero can be missed. The lint currently excludes `f16` and `f128` due to equality support notes. It does not reason about deliberate NaN payload or signaling behavior.

## Test and Build Signals

Tests should cover `0.0f32 / 0.0`, `0.0f64 / 0.0`, nonzero divisions, integer zero division, expressions that const-eval or fail to const-eval, and macro contexts. Build signals include `Constant` variant and const-eval API compatibility.
