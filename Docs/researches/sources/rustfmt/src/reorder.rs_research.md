# Research: sources/rustfmt/src/reorder.rs

## Purpose
This file implements reordering and regrouping for consecutive `use`, `extern crate`, and module declaration items during formatting.

## Important APIs/Data Structures
`compare_items` orders module and extern-crate items, using edition-specific version sort. `ReorderableItemKind` classifies items as extern crate, module, use, or other and decides whether they can be reordered/regrouped. `group_imports` splits use trees into standard, external, and local groups.

## Control Flow
`FmtVisitor::visit_items_with_reordering` walks item slices, groups consecutive reorderable/regroupable items, and delegates them to `walk_reorderable_or_regroupable_items`. That helper respects blank-line group boundaries and file-line ranges, then calls `rewrite_reorderable_or_regroupable_items` to normalize imports or sort module/extern declarations.

## Dependencies
It depends on rustc AST/attributes, config import grouping and reorder options, import normalization, item rewriting, list formatting, version sorting, line ranges, skip detection, and `FmtVisitor`.

## Integration Points
The main item visitor calls `visit_items_with_reordering` to format item lists. Import-specific paths integrate with `UseTree` normalization and `imports_granularity`.

## Risks
Reordering must preserve comments, skip attributes, macro-use ordering, blank-line grouping, and partial-format line ranges. Import normalization plus grouping can change statement boundaries, so comment association through `ListItem` is critical.

## Test/Build Signals
No unit tests are local. Signals include fixtures for import grouping modes, reorder disabled/enabled, `#[macro_use]`, `#[rustfmt::skip]`, comments between imports, module version sorting in later editions, and file-line restricted formatting.
