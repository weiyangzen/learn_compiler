# Research: sources/rust/src/tools/rustfmt/src/reorder.rs

## Purpose
This file reorders and groups top-level reorderable items: `use`, `extern crate`, and external `mod` declarations.

## Important APIs/data structures
`ReorderableItemKind` classifies items and encodes whether they can be reordered, regrouped, or grouped with adjacent items. `compare_items` defines sort order for modules and extern crates. `rewrite_reorderable_or_regroupable_items` performs rewriting, sorting, and import grouping.

## Control flow
`FmtVisitor::visit_items_with_reordering` scans consecutive items, groups reorderable runs, and delegates to `walk_reorderable_or_regroupable_items`. That method respects blank-line grouping, file-line ranges, and skipped items before pushing a combined rewrite.

## Dependencies
The file depends on import normalization and rewriting, list formatting, item rewriting, version sorting, config options `reorder_imports`, `reorder_modules`, and `group_imports`, and `FmtVisitor`.

## Integration points
This is part of item visitation. It affects output ordering before individual item formatting and uses `UseTree` normalization for import granularity and grouping.

## Risks
Reordering can change semantics when attributes such as `macro_use` or `rustfmt::skip` are involved, so those are excluded. Import grouping must preserve comments attached to original use items.

## Test/build signals
Tests should cover import sorting, grouped imports, comments on imports, `macro_use` extern crates, skipped items, module declaration sorting, style-edition version sorting, and file-line-limited formatting.
