# Research: sources/rust/src/tools/rust-analyzer/crates/ide-assists/src/handlers/merge_imports.rs

## Purpose
This handler implements `merge_imports`, merging neighboring or selected `use` items/use trees with common prefixes into a grouped import form such as `use std::{fmt::Formatter, io};`.

## Important APIs/Data Structures
- `merge_imports(acc, ctx)` is the assist entry point.
- Local trait `Merge` abstracts merging for both `ast::Use` and `ast::UseTree`.
- `Edit` records either removal of a merged-away import/tree or replacement of the original node with the merged form.
- `try_merge_imports` and `try_merge_trees` from `ide_db::imports::merge_imports` perform the actual import tree combination.
- `InsertUseConfig` and `ImportGranularity` influence merge behavior for full use items.

## Control Flow
With an empty selection, the assist finds the top use tree at the cursor, gets its containing `use` item, and tries to merge it with a previous or next neighbor. With a non-empty selection, it finds selected sibling nodes under the covering element and chooses a merge mode based on the first selected node: either selected `use` items or selected `UseTree` siblings.

The selected or neighbor items are folded into the first item via `try_merge_from`. For each successful merge, later items are scheduled for removal and the first item is scheduled for replacement. The edit closure creates a syntax editor on the parent node, removes neighboring syntax through `Removable` left/right handling, and replaces the first node with the merged syntax.

## Dependencies
The handler depends on import merging helpers from `ide_db`, syntax neighbor discovery, AST matching, removable syntax utilities, and assist configuration for insert-use granularity.

## Integration Points
The assist uses `AssistId::refactor_rewrite("merge_imports")`. It respects the user's `insert_use` configuration, especially when deciding `MergeBehavior::One` versus crate-level grouping for use items.

## Risks
Merge applicability is constrained to syntactic neighbors or selected siblings. If selected nodes are not homogeneous `Use` or `UseTree` nodes, the assist is unavailable. Removal relies on neighboring punctuation/trivia removal helpers, so formatting around comments or unusual separators can be sensitive.

## Test/Build Signals
Tests exercise merging adjacent use items, selected groups of use items, selected use-tree siblings, config-driven granularity, non-mergeable imports, and target ranges. Cov marks distinguish neighbor and selection merge paths.
