# Research: sources/rustfmt/src/vertical.rs

## Purpose
This module implements vertical alignment for struct fields and struct literal fields. It groups alignable items, computes prefix widths, and rewrites list items so colons or field values can line up when the configured alignment threshold allows it.

## Important APIs/Data Structures
- `AlignedItem` abstracts over AST nodes that can participate in alignment, requiring skip detection, span access, prefix rewriting, and full aligned-item rewriting.
- Implementations for `ast::FieldDef` and `ast::ExprField` connect alignment to struct definitions and struct literals.
- `rewrite_with_alignment` is the public entry point for recursively formatting aligned groups.
- `struct_field_prefix_max_min_width`, `rewrite_aligned_items_inner`, and group helpers decide prefix width, list tactic, and separator behavior.

## Control Flow
`rewrite_with_alignment` first groups fields according to `struct_field_align_threshold`, rewrites the initial group, and recurses into the remaining fields when a later group must be separated. The inner formatter computes max/min prefix widths, disables alignment if the spread exceeds threshold, itemizes fields, chooses horizontal or vertical list tactic, and rewrites without alignment when the whole list fits horizontally.

## Dependencies
The module depends on rustc AST/spans, `itertools` folding, comment preservation, config list tactics, struct-field and expression-field rewriters, list formatting utilities, `RewriteContext`, `Shape`/`Indent`, span utilities, and skip/attribute utilities.

## Integration Points
Struct definition and struct literal formatting call into this module when field alignment may apply. It shares list formatting with other rustfmt modules and delegates actual field text construction back to item/expression formatters.

## Risks
Comment boundaries between alignment groups are subtle; wrong `init_last_pos` calculation can attach comments to the wrong group. Alignment threshold math can unexpectedly disable or force alignment. Horizontal fallback must rewrite items without padding to avoid unnecessary spacing changes.

## Test/Build Signals
Relevant signals are fixtures for struct field alignment, visual vs block indentation, comments between fields, skipped fields, and trailing separators. Regressions appear as fixture diffs in aligned field output or missing preserved comments.
