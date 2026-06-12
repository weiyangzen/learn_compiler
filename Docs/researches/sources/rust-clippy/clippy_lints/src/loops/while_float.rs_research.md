# Research: sources/rust-clippy/clippy_lints/src/loops/while_float.rs

## Purpose
This file implements `WHILE_FLOAT`, warning on while-loop conditions that compare floating-point values.

## Important APIs/data structures
The entry point is `check(cx, condition)`. Helper `is_float_type` asks typeck whether an expression has a floating-point type.

## Control flow
The checker only matches binary condition expressions. If both operands type-check as floating point, it emits a lint on the condition span with the message `while condition comparing floats`.

## Dependencies
The module depends on rustc HIR `ExprKind::Binary`, `LateContext`, typeck expression types, and `span_lint`.

## Integration points
`loops/mod.rs` calls this for every parsed while loop after obtaining its condition expression. It does not inspect body mutation or loop progress; that is handled by other while-loop lints.

## Risks
The lint is intentionally broad and does not verify that the float value is incremented or that rounding error can affect termination. It only catches direct binary comparisons in the condition.

## Test/build signals
Tests should cover float-float comparisons, mixed float/integer conditions, non-binary conditions, nested comparisons, macros, and common operators such as `<`, `<=`, `!=`, and `>`.
