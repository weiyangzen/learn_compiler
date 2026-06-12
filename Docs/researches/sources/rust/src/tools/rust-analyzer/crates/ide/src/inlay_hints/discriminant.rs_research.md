# Research: sources/rust/src/tools/rust-analyzer/crates/ide/src/inlay_hints/discriminant.rs

## Purpose
This file implements enum variant discriminant inlay hints, displaying the computed numeric discriminant for variants.

## Important APIs/Data Structures
The public entry is `pub(super) fn enum_hints(...) -> Option<()>`; per-variant logic is in `variant_hints`. It uses `DiscriminantHints`, `hir::Semantics`, enum definitions from `sema.to_def`, and variant `eval` results. Hints use `InlayKind::Discriminant`, optional lazy tooltips, and optional lazy `TextEdit` insertion.

## Control Flow
The enum pass exits when disabled, skips data-carrying enums under `Fieldless`, and skips data-carrying enums without primitive integer `repr` because their discriminants are not stable. It iterates variants, skipping const-generic-like variants, evaluates each variant's discriminant, formats decimal and hexadecimal values for larger numbers, and places the hint after the variant name or field list. If evaluation succeeds, it attaches an edit that materializes `= value`.

## Dependencies
The file depends on HIR enum/variant semantic evaluation, syntax enum and variant AST nodes, `ide_db::text_edit::TextEdit`, and shared inlay hint config/types.

## Integration Points
The traversal calls `enum_hints` for enum declarations. Its edits can turn implicit discriminants into explicit source. The hint resolve parent is the whole enum range.

## Risks
Discriminant stability depends on enum representation and whether variants carry data; this file encodes that policy. Evaluation failures become `?` hints with error tooltips, so callers must handle non-editable failure hints. Range handling must cover tuple and record variant field lists correctly.

## Test/Build Signals
Tests cover fieldless enums, mixed data-carrying enums with and without `repr`, `Fieldless` mode, edits, negative values, and hexadecimal formatting behavior.
