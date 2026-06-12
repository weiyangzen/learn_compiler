# Research: sources/rust/src/tools/rust-analyzer/crates/ide-completion/src/completions/macro_def.rs

## Purpose

This file completes macro metavariable fragment specifiers, such as `expr`, `ident`, `pat`, and `tt`, inside macro definitions.

## Important APIs/Data Structures

The production entry point is `complete_macro_segment(acc, ctx)`. It iterates the static `MACRO_SEGMENTS` slice and builds `CompletionItem`s with `SymbolKind::BuiltinAttr`.

`MACRO_SEGMENTS` contains standard fragment kinds plus edition-sensitive additions such as `expr_2021` and `pat_param`.

## Control Flow

There is no branching beyond iterating the fixed segment list. Each label is converted into a completion item at `ctx.source_range()` with the current edition, then added to the accumulator.

## Dependencies

The file depends on `ide_db::SymbolKind` and crate-local `CompletionItem`, `Completions`, and `CompletionContext`.

## Integration Points

This function is used when `CompletionAnalysis::MacroSegment` identifies a fragment-specifier position in a macro matcher. It does not inspect HIR scope or user configuration.

## Risks

The main risk is staleness: Rust may add, remove, or edition-gate macro fragment specifiers. Because the list is hard-coded, keeping it aligned with parser and language behavior requires explicit maintenance.

## Test/Build Signals

This file has no local test module. Validation should come from macro-definition completion tests in the surrounding crate and from build failures if a fragment name or symbol kind API changes.
