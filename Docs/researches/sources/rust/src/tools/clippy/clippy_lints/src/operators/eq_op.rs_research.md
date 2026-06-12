# Research: sources/rust/src/tools/clippy/clippy_lints/src/operators/eq_op.rs

## Purpose

Implements EQ_OP for equal operands in comparisons, logical/bitwise operations, subtraction/division-like expressions, and `assert_eq!`/`assert_ne!` macro arguments outside tests.

## Important APIs/Data Structures

`check_assert` analyzes macro invocations. `check` analyzes binary expressions whose operator is considered useless with equal expressions. Both use `eq_expr_value` for semantic expression equality.

## Control Flow

`check_assert` finds local assert-eq/ne macro calls, extracts arguments, ignores test functions, and lints identical arguments. `check` filters operators with `is_useless_with_eq_exprs`, compares operands in the expression syntax context, ignores tests, and adds a NaN note for `x != x` on floats.

## Dependencies

Depends on Clippy macro utilities, `is_in_test_function`, `is_useless_with_eq_exprs`, rustc HIR binary operators, and diagnostics.

## Integration Points

Called at the start of `Operators::check_expr`, with macro assertion checking performed before expression-kind dispatch. `operators/mod.rs` skips some macro-not operands to reduce false positives.

## Risks

Calls and effectful expressions are limited by `eq_expr_value`. Test functions are excluded because repeated operands are common in assertion tests.

## Test/Build Signals

Signals include UI tests for equal operands, float NaN note, assertion macros, debug assertions, tests vs non-tests, and macro-generated expressions.
