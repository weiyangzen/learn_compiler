# Research: sources/rust-clippy/clippy_lints/src/casts/cast_nan_to_int.rs

## Purpose

`cast_nan_to_int.rs` implements `CAST_NAN_TO_INT`, warning when a compile-time-known NaN is cast to an integer.

## Important APIs/Data Structures

The entry point is `check(cx, expr, cast_expr, from_ty, to_ty)`. Helper `is_known_nan` evaluates the operand through `ConstEvalCtxt` and checks `Constant::F32` or `Constant::F64` for NaN.

## Control Flow

`check` requires a floating-point source type, an integral target type, and constant evaluation proving the operand is NaN. It emits a note that the cast always evaluates to zero.

## Dependencies

Dependencies include Clippy const evaluation and diagnostics, rustc HIR expressions, type APIs, `LateContext`, and the parent lint constant.

## Integration Points

This module is called from the numeric branch of `Casts::check_expr` after source and target types are known.

## Risks

Risks include constant-evaluation coverage and future float types. The file explicitly notes `f16` and `f128` are not handled until NaN checks are available.

## Test/Build Signals

Build signals are successful use of `ConstEvalCtxt`. Tests should cover literal NaN, const NaN expressions, non-NaN floats, non-constant floats, float-to-float casts, and future unsupported float widths.
