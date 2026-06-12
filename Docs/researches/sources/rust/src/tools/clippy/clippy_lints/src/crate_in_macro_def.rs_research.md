# Research: sources/rust/src/tools/clippy/clippy_lints/src/crate_in_macro_def.rs

## Purpose
This file implements `CRATE_IN_MACRO_DEF`, detecting `crate::` references inside exported macro definitions where `$crate::` is usually intended.

## Important APIs/data structures
It is an early lint pass over AST items. Helpers include `is_macro_export`, `contains_unhygienic_crate_reference`, `is_crate_keyword`, and `is_token`. The token walker scans `TokenStream` recursively.

## Control flow
`check_item` matches macro definitions with a `#[macro_export]` attribute. It scans the macro body token stream for a `crate` keyword followed by `::`, while tracking whether the previous token was `$` so `$crate::` is not flagged. Nested delimited token trees are searched recursively. The lint suggests replacing `crate` with `$crate`.

## Dependencies
It depends on rustc AST item and attribute structures, token streams, token kinds, early lint infrastructure, spans, symbols, and diagnostics.

## Integration points
Because it is an `EarlyLintPass`, it operates before macro expansion and can inspect macro definition tokens directly.

## Risks
The token scan must preserve macro hygiene semantics and avoid flagging intentional `$crate`. It only applies to exported macros because non-exported macro references have different risk.

## Test/build signals
Tests should cover exported and non-exported macros, nested token groups, `$crate::` suppression, plain `crate::` detection, comments/spacing, and allow attributes on macro definitions.
