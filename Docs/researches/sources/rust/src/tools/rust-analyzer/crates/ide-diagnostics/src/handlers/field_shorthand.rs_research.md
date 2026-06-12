# Research: sources/rust/src/tools/rust-analyzer/crates/ide-diagnostics/src/handlers/field_shorthand.rs

## Purpose
This file implements the Clippy-style diagnostic and fix for replacing `field: field` with shorthand `field` in record expressions and patterns.

## Important APIs/Data Structures
`field_shorthand` dispatches on `ast::RecordExpr` and `ast::RecordPat`. `check_expr_field_shorthand` and `check_pat_field_shorthand` build `TextEdit`s and `SourceChange`s. Diagnostics use `DiagnosticCode::Clippy("redundant_field_names")`.

## Control Flow
The dispatcher matches the syntax node kind. Each checker iterates record fields, requires both a field name and expression/pattern, compares their raw text, skips tuple-index fields, then replaces the full field node with just the field name. The diagnostic range is the original field syntax range and the fix is attached immediately.

## Dependencies
It depends on `ide_db::text_edit::TextEdit`, `SourceChange`, `EditionedFileId`, `FileRange`, and syntax AST matching helpers.

## Integration Points
Unlike many HIR-backed handlers, this runs directly over syntax nodes and appends diagnostics to an accumulator. It integrates with source-change application through `SourceChange::from_text_edit`.

## Risks
Comparison uses raw syntax text, so it intentionally only catches simple identical names. It avoids tuple fields but does not perform semantic equivalence checks. Allow attributes must be respected by the surrounding diagnostic filtering.

## Test/Build Signals
Tests cover expression and pattern shorthand fixes, no diagnostic for tuple fields or non-identical bindings, multi-field records, and allowing `clippy::redundant_field_names`.
