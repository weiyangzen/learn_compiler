# Research: sources/rust/src/tools/clippy/clippy_lints/src/items_after_statements.rs

## Purpose
This file implements `ITEMS_AFTER_STATEMENTS`, a pedantic lint that reports item declarations appearing after non-item statements in the same block. The intent is to reduce confusion caused by Rust items being scoped for the whole block even when textually placed after statements.

## Important APIs/Data Structures
The lint is a simple `LateLintPass` named `ItemsAfterStatements`. It consumes `rustc_hir::Block`, `StmtKind`, and `ItemKind`, and emits `span_lint_hir` diagnostics. The pass uses block and item `SyntaxContext` values to reason about macro expansion boundaries.

## Control Flow
`check_block` first ignores blocks with fewer than two statements. It skips leading item statements, then finds later item statements. Macro items are filtered out because macros can observe only earlier locals. The pass stops scanning once an item has a different syntax context than the block, which avoids linting items introduced by macros after normal statements. It lazily checks whether the block span is from an external macro only when a lint candidate exists.

## Dependencies
The file depends on HIR statement/item classification, `LateContext` access to `tcx.hir_item`, source-map macro checks through `LintContext`, and Clippy diagnostics.

## Integration Points
`lib.rs` declares `mod items_after_statements;` and registers `ItemsAfterStatements` in the late lint pass array. The lint is standalone and has no configuration.

## Risks
The main risks are macro hygiene false positives and confusing diagnostics for macro-generated items. The implementation avoids macro item declarations, external macro blocks, and syntax-context mismatches. It intentionally does not suggest a rewrite, so users must move declarations manually.

## Test/Build Signals
Tests should verify no warning for leading items, warnings for later functions/types/modules after statements, no warning for item-like macro declarations, and no warning from external macro expansions. Build signals are declaration through `declare_lint_pass!` and successful late-pass registration.
