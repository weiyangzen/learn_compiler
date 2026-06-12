# Research: sources/rust/src/tools/rust-analyzer/crates/ide/src/inlay_hints/binding_mode.rs

## Purpose
This file renders inlay hints for implicit pattern binding modes and pattern reference adjustments. It makes match ergonomics visible, for example showing implicit `&`, `&mut`, `ref`, and `ref mut` around patterns.

## Important APIs/Data Structures
The entry point is `pub(super) fn hints(...) -> Option<()>` for one `ast::Pat`. It consumes `Semantics::pattern_adjustments` and `Semantics::binding_mode_of_pat`. Hints are `InlayKind::BindingMode`, with lazy text edits built through `TextEditBuilder`. It uses `hir::BindingMode` and `hir::Mutability` to distinguish move, shared ref, and mutable ref modes.

## Control Flow
The function exits unless `binding_mode_hints` is enabled. It computes a display range, widening through outer paren patterns when relevant and special-casing `@` identifier patterns. It builds a leading hint from reference adjustments, adds explicit `ref`/`ref mut` hints for identifier patterns that lack written `ref`/`mut`, and wraps unparenthesized or-patterns with synthetic parentheses when adjustments apply. If any hints were emitted for this pattern, it attaches a shared lazy edit that inserts all corresponding hint text at before/after positions.

## Dependencies
The file depends on `hir` binding-mode analysis through `FamousDefs(sema, _)`, `syntax::ast` pattern nodes, `ide_db::text_edit`, and crate inlay hint primitives.

## Integration Points
The parent traversal calls this for pattern nodes. It complements `bind_pat.rs`, which shows the resulting type, by explaining how the pattern was implicitly adjusted to reach that type. Text edits can materialize the implicit binding syntax in source.

## Risks
Pattern ergonomics are subtle for nested tuples, `@` patterns, or-patterns, and parenthesized patterns; range or edit mistakes can produce confusing displays or invalid pattern syntax. The function assumes `pattern_adjustments` order maps directly to a readable sequence of reference operators.

## Test/Build Signals
Inline tests cover function parameters, let patterns, match arms, mutable and shared references, nested references, or-pattern parenthesization, complex identifier patterns, and edit materialization.
