# Research: sources/rust/src/tools/clippy/clippy_lints/src/operators/numeric_arithmetic.rs

## Purpose

Tracks and emits the FLOAT_ARITHMETIC restriction lint for floating-point arithmetic while avoiding duplicate diagnostics and constants.

## Important APIs/Data Structures

`Context` stores the currently linted expression ID and an optional constant body span. Public methods are `check_binary`, `check_negate`, `expr_post`, `enter_body`, and `body_post`.

## Control Flow

`check_binary` skips nested or constant expressions, ignores logical/bitwise/comparison operators, and lints when both operands peel to floating-point types. `check_negate` lints nonconstant float negation. Body hooks maintain `const_span` for const/static bodies, and `expr_post` clears the active expression ID after leaving it.

## Dependencies

Depends on Clippy const evaluation, rustc HIR bodies/expressions, body-owner classification, spans, type checking, and diagnostics.

## Integration Points

Owned by `Operators` as `arithmetic_context` and called from binary, assign-op, unary, body-enter, body-exit, and expression-post hooks.

## Risks

State management is important: stale `expr_id` or `const_span` values would suppress unrelated diagnostics. The lint intentionally ignores constants and many non-arithmetic operators.

## Test/Build Signals

Signals include UI tests for float binary arithmetic, unary negation, nested expressions producing one diagnostic, const/static suppression, and body-boundary behavior.
