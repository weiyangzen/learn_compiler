# Research: sources/rust/src/tools/clippy/clippy_lints/src/bool_assert_comparison.rs

## Purpose
This file implements `BOOL_ASSERT_COMPARISON`, which rewrites assert equality/inequality against boolean literals into `assert!`/`debug_assert!` forms.

## Important APIs/Data Structures
Helpers include `extract_bool_lit`, which detects non-expanded boolean literals, and `is_impl_not_trait_with_bool_out`, which verifies the non-literal expression supports `!` with boolean output. The pass is declared with `declare_lint_pass!`.

## Control Flow
`check_expr` finds assert-eq or assert-ne macro calls, extracts both arguments, identifies exactly one boolean literal, verifies the other expression is `Copy` and can be negated, then builds a multipart suggestion that changes the macro name, removes the literal comparison portion, and inserts the simplified boolean expression.

## Dependencies
It depends on Clippy macro helpers, diagnostics, source span walking, suggestions, type utilities, rustc AST/HIR literals, rustc type normalization/projection APIs, lint context, and symbols.

## Integration Points
The lint runs as a late pass after macro and type information is available. It depends on rustc diagnostic names for assert macros.

## Risks
Suggestion construction is span-sensitive and must preserve macro hygiene. The lint skips non-`Copy` expressions to avoid changing ownership behavior. Custom `Not` implementations are handled only when output normalizes to bool.

## Test/Build Signals
Tests should cover assert_eq/assert_ne and debug variants, literal on either side, custom boolean-like `Not`, non-Copy values, both-literal cases, and macro spans.
