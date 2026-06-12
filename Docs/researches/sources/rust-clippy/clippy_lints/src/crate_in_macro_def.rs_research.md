# Research: sources/rust-clippy/clippy_lints/src/crate_in_macro_def.rs

## Purpose
This file implements `CRATE_IN_MACRO_DEF`, an early lint that detects `crate::` references inside macro definitions where `$crate::` is usually intended.

## Important APIs and Data Structures
- `CrateInMacroDef` is an early lint pass.
- `check_item` scans AST macro definitions.
- `contains_unhygienic_crate_reference` recursively walks token streams looking for `crate` followed by `::` without a preceding dollar token.
- `is_crate_keyword` and `is_token` classify token trees.

## Control Flow
The pass inspects AST items that represent macro definitions and avoids cases where the lint is explicitly allowed on the macro item. It searches the macro token stream recursively, including delimited substreams. When it finds a bare `crate::` path that is not part of `$crate::`, it emits a suggestion replacing the `crate` token with `$crate`.

## Dependencies
The file depends on rustc AST items, attributes, token streams, token trees, token kinds, spans, early lint APIs, and keyword symbols. It uses Clippy diagnostics for the suggestion.

## Integration Points
Because macro definitions are token-level AST constructs, this lint runs as an `EarlyLintPass`, before HIR lowering. It integrates with macro hygiene by distinguishing `$crate` from `crate`.

## Risks
Token-level scanning can miss intent: `crate::` inside a macro can be deliberate. Recursive scanning must preserve the previous-dollar state correctly so `$crate` is not linted. Attribute-based allow handling is important because the lint documentation recommends allowing intentional uses on the macro definition.

## Test and Build Signals
Tests should cover exported and non-exported macros, nested token trees, `$crate::` suppression, bare `crate::` suggestions, explicit allow attributes, and multiple macro arms. Build signals include rustc AST macro representation or token API changes.
