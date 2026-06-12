# Research: sources/rust/src/tools/rust-analyzer/crates/ide-completion/src/completions/record.rs

## Purpose

This file completes missing fields in record expressions and record patterns. It also adds a functional update completion using `..Default::default()` when a record literal has missing fields and the target type implements `Default`.

## Important APIs/Data Structures

The production entry points are `complete_record_pattern_fields`, `complete_record_expr_fields`, and `add_default_update`. The private helper `complete_fields` turns `(hir::Field, hir::Type)` pairs into field completion items.

The code uses semantic record APIs such as `type_of_pat`, `type_of_expr`, `record_pattern_matched_fields`, and `record_literal_matched_fields`. It synthesizes a minimal `DotAccess` to reuse field rendering through `acc.add_field`.

## Control Flow

Pattern completion requires `PatternContext.record_pat`. It computes the pattern type and missing fields. Unions are special-cased: semantic missing-field APIs return empty for unions, so an empty union pattern gets all union fields while a non-empty one returns early.

Expression completion computes the record expression type and similar missing-field data. For non-unions, if fields are missing and no functional update already exists, it offers `..Default::default()` when applicable. If completion follows a single dot prefix, it offers a completion that inserts the second dot and returns. Otherwise, it completes each missing field.

`add_default_update` checks `core::default::Default` through famous defs and trait implementation queries, then emits a high-relevance field-like completion.

## Dependencies

Dependencies include syntax record ASTs, HIR fields/types/ADTs/unions, famous definitions, completion relevance, symbol kinds, and dot-access field rendering infrastructure.

## Integration Points

This file is used from record expression and pattern completion contexts. Reusing `acc.add_field` aligns field labels, types, snippets, and visibility behavior with ordinary dot-field completion, even though the file notes this synthesis is not ideal.

## Risks

Union behavior is manually patched around semantic APIs, so changes in semantic missing-field behavior could make the special case stale. The fake `DotAccess` used for field rendering may diverge from what record-field completions actually need. Functional update suggestions must not appear when `..` already exists or when `Default` is unavailable.

## Test/Build Signals

Tests cover struct literal edits, shorthand fields, snippet-disabled enum variants, `Self` and submodule record construction, field completion from submodules, union cases, functional update, one-dot update completion, and visibility/snippet behavior. Focused validation should run record completion tests in the `ide-completion` crate.
