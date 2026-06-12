# Research: sources/rust-clippy/clippy_lints/src/operators/eq_op.rs

## Purpose
Flags equal operands in operators and identical arguments in assert equality macros outside test functions.

## Important APIs/Data Structures
`check` handles binary expressions. `check_assert` handles `assert_eq!`, `assert_ne!`, `debug_assert_eq!`, and `debug_assert_ne!` macro calls.

## Control Flow
For operators, the lint requires `is_useless_with_eq_exprs` and semantic expression equality, then adds a NaN note for `!=` on floats. For assert macros, it extracts arguments from macro backtraces and skips tests.

## Dependencies
Uses `eq_expr_value`, `is_in_test_function`, macro utilities, `is_useless_with_eq_exprs`, symbols, and diagnostic helpers.

## Integration Points
`check_assert` runs before expression-kind dispatch in `operators/mod.rs`; `check` runs for non-expanded binary expressions unless operands are macro-generated negations.

## Risks
False positives in tests are avoided by skipping test functions. Function or method calls may be intentionally excluded upstream by expression-equality rules.

## Test/Build Signals
Tests should cover binary operators, float NaN note, assert macros, debug assert macros, test function suppression, and macro locality.
