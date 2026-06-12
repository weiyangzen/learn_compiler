# Research: sources/rust/src/tools/clippy/clippy_lints/src/casts/cast_nan_to_int.rs

## Purpose
This file implements `CAST_NAN_TO_INT`, warning when a compile-time-known floating-point NaN is cast to an integer.

## Important APIs/data structures
`check(cx, expr, cast_expr, from_ty, to_ty)` tests source and target type classes. `is_known_nan` uses `ConstEvalCtxt` and `Constant::F32/F64` to evaluate the cast operand.

## Control flow
The check runs in the numeric branch of `casts/mod.rs`. It requires a floating-point source, an integral target, and successful constant evaluation to a NaN value. It then emits a note that the cast always evaluates to zero.

## Dependencies
It depends on Clippy constant evaluation, rustc type predicates, `LateContext`, and diagnostics. The code currently handles `f32` and `f64` constants.

## Integration points
The lint is a focused post-filter after `casts/mod.rs` has identified an explicit cast with numeric source and target.

## Risks
Only known constants are linted; runtime NaN possibilities are outside scope. Future `f16`/`f128` support would need explicit handling. Constant-evaluation failures suppress the lint.

## Test/build signals
Tests should cover literal NaN expressions, non-NaN floats, non-constant expressions, `f32` and `f64`, and integer target variants. Build signals include compatibility with Clippy constant APIs.
