# Research: sources/rust/src/tools/rustfmt/src/vertical.rs

## Purpose
Implements vertical alignment for struct fields and expression fields when rustfmt is configured to align fields or use visual-style layouts.

## Important APIs/Data Structures
Important APIs include the `AlignedItem` implementations for `ast::FieldDef` and `ast::ExprField`, `rewrite_aligned_items`, `rewrite_with_alignment`, `struct_field_prefix_max_min_width`, `rewrite_aligned_items_inner`, and `group_aligned_items`.

## Control Flow
The module computes prefix/name/type widths, groups consecutive alignable items, rewrites each item with enough padding to align selected columns, and falls back to ordinary item/list formatting when comments, attributes, or width constraints prevent alignment. It uses span-derived snippets to preserve missing comments.

## Dependencies
Depends on `rustc_ast`, `itertools`, list configuration, field/expression rewriting helpers, `RewriteContext`, `Shape`, `SpanUtils`, and utility functions such as `is_same_visibility` and `last_line_width`.

## Integration Points
Called by struct and expression formatting paths that need field alignment. It coordinates with list formatting and item rewriting so aligned output still respects max width and comment preservation.

## Risks
Alignment is sensitive to width calculations, comments, attributes, visibility prefixes, and per-style configuration. Incorrect grouping can produce unstable diffs or columns that overflow the configured width.

## Test/Build Signals
Relevant signals are alignment fixtures such as block-style/visual-style tests and any struct literal or field declaration tests that compare target output.
