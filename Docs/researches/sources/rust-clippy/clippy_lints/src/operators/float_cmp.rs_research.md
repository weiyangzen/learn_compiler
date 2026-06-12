# Research: sources/rust-clippy/clippy_lints/src/operators/float_cmp.rs

## Purpose
Warns on strict equality or inequality comparisons involving floats or arrays of floats, separating local and constant comparisons into different lints.

## Important APIs/Data Structures
`check` is the entry point. Helpers include `get_lint_and_message`, `is_allowed`, `is_signum`, `is_float`, and `is_array`.

## Control Flow
The lint handles `==` and `!=` when the left operand is float-like. It classifies constant operands, permits zero and infinities, skips signum comparisons and equality-like functions, then suggests margin-based comparison for scalar floats.

## Dependencies
Uses `ConstEvalCtxt::eval_with_source`, `parent_item_name`, `Sugg`, type inspection, symbols, and `span_lint_and_then`.

## Integration Points
Called by `operators/mod.rs` for binary expressions and emits either `FLOAT_CMP` or `FLOAT_CMP_CONST`.

## Risks
Only checking float-ness from the left side assumes rustc type checking ensures compatible operands. Array suggestions are intentionally omitted.

## Test/Build Signals
Tests should cover scalar floats, float arrays, constants, zero/infinity allowances, signum, function-name exemptions, and both equality operators.
