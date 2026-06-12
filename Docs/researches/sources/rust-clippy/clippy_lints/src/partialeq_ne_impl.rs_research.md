# Research: sources/rust-clippy/clippy_lints/src/partialeq_ne_impl.rs

## Purpose
Warns when an implementation of `PartialEq` manually defines `ne`, which should use the default negation of `eq`.

## Important APIs/Data Structures
Defines `PARTIALEQ_NE_IMPL` and `PartialEqNeImpl`.

## Control Flow
`check_item` filters to non-derived impl items for the language `eq_trait`, then iterates impl items and reports any item named `ne`.

## Dependencies
Uses HIR `ItemKind::Impl`, rustc lang items, derived detection, symbols, and `span_lint_hir`.

## Integration Points
Standalone late lint pass over items.

## Risks
Only direct `PartialEq` impls are relevant. Derived implementations are skipped to avoid compiler-generated code.

## Test/Build Signals
Tests should cover manual `ne`, only `eq`, derived `PartialEq`, non-PartialEq traits with `ne`, and span location.
