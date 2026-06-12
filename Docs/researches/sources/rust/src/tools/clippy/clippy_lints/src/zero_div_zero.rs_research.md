# Research: sources/rust/src/tools/clippy/clippy_lints/src/zero_div_zero.rs

## Purpose
This file implements `ZERO_DIVIDED_BY_ZERO`, a complexity lint that recommends `f32::NAN` or `f64::NAN` instead of `0.0 / 0.0`.

## Important APIs/Data Structures
- `ZeroDiv` is a late lint pass.
- Detection uses `ConstEvalCtxt` and `Constant::{F32,F64}`.

## Control Flow
`check_expr` matches binary division, evaluates both operands in the local span context, and requires both to be floating zero constants. It chooses `f64::NAN` if either operand is f64, otherwise `f32::NAN`, and emits help rather than an automatic replacement.

## Dependencies
It uses Clippy constant evaluation and diagnostics, rustc HIR binary operations, late lint APIs, and constant value representations.

## Integration Points
The lint runs after type checking so constant evaluation can identify simple float zero expressions. It is independent of macro-specific logic.

## Risks
The comment notes constant evaluation does not fold many float operations, so the lint intentionally misses expressions such as `0.0 / (2.0 - 2.0)`. Floating support for f16/f128 is deferred until equality support is available.

## Test/Build Signals
Tests should cover f32/f64 literals, mixed precision, nonzero divisions, integer zero division, constant expression limitations, and macro contexts. Build signals include constant representation changes.
