# Research: sources/rust/src/tools/clippy/clippy_lints/src/methods/iterator_step_by_zero.rs

## Purpose
Warns that `Iterator::step_by(0)` will panic at runtime.

## Important APIs/Data Structures
The entry point is `check(cx, expr, arg)`. It uses `ConstEvalCtxt` and `Constant::Int(0)` to identify a zero step.

## Control Flow
The function confirms the method belongs to the `Iterator` trait, evaluates the argument as a constant, and emits `ITERATOR_STEP_BY_ZERO` if the value is zero.

## Dependencies
Uses Clippy diagnostics and constant evaluation, rustc HIR expressions, type-based method resolution, and the `Iterator` diagnostic symbol.

## Integration Points
Called from method-call lint dispatch for `step_by` invocations. It reports through the parent methods lint declaration.

## Risks
The check is deliberately narrow. It may miss runtime-zero expressions that cannot be locally evaluated, but it avoids false positives for dynamic values.

## Test/Build Signals
Tests should include literal zero, constant zero, nonzero constants, dynamic arguments, and non-iterator methods named `step_by`.
