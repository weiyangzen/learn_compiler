# Research: sources/rust-clippy/clippy_lints/src/bool_assert_comparison.rs

## Purpose

`bool_assert_comparison.rs` implements `BOOL_ASSERT_COMPARISON`, rewriting `assert_eq!` or `assert_ne!` comparisons against literal booleans into simpler `assert!` or `debug_assert!` forms.

## Important APIs/Data Structures

The pass is `BoolAssertComparison`. Helpers are `extract_bool_lit` and `is_impl_not_trait_with_bool_out`. The implementation uses `root_macro_call_first_node`, `find_assert_eq_args`, `Sugg`, trait lookup for `Not`, and copy-type checks.

## Control Flow

`check_expr` identifies root `assert_eq!`, `debug_assert_eq!`, `assert_ne!`, or `debug_assert_ne!` calls, extracts their compared expressions, and proceeds only when exactly one side is a non-expanded boolean literal. It verifies the other expression implements `Not<Output = bool>` and is `Copy`, then emits a multipart suggestion that renames the macro, removes the literal argument, and inserts the correct negated or double-negated expression.

## Dependencies

Dependencies include Clippy macro utilities, source-context helpers, suggestion builders, trait and copy-type utilities, rustc HIR literal/expression types, type normalization APIs, and diagnostic symbols.

## Integration Points

This lint integrates with macro expansion metadata rather than plain HIR binary expressions, so it specifically targets assert-like macro calls while preserving call-site spans.

## Risks

Risks include ownership changes from replacing `assert_eq!` with `assert!`, which is why non-`Copy` expressions are skipped. Types with custom `Not` behavior are allowed only when the output normalizes to `bool`.

## Test/Build Signals

Build signals are compilation against rustc macro diagnostic names and trait APIs. Tests should cover eq/ne variants, debug variants, literal on either side, non-bool literals, two literal bools, non-`Copy` values, and custom `Not` implementations.
