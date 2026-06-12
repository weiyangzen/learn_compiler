# Research: sources/rust-clippy/clippy_lints/src/attrs/mixed_attributes_style.rs

## Purpose
This file detects items that mix inner and outer attributes of the same logical kind.

## Important APIs/data structures
`SimpleAttrKind` normalizes attributes into either `Doc` or `Normal(Vec<Symbol>)`. Public `check(cx, item_span, attrs)` tracks inner and outer kinds in `FxHashSet`s. Helpers `lint_mixed_attrs` and `attr_in_same_src_as_item` handle reporting and source-file filtering.

## Control flow
The checker determines the source file for the item, skips expansion-originated or cross-file attributes, converts each attribute to a simple kind, and lints when the same kind appears in both inner and outer style. The diagnostic spans from the first to last non-expanded attribute.

## Dependencies
It depends on rustc AST attribute kinds/styles, source map lookup, `Arc<SourceFile>` identity, and parent lint `MIXED_ATTRIBUTES_STYLE`.

## Integration points
Called during early attribute analysis for items with raw AST attributes.

## Risks
Cross-source attributes are skipped to avoid confusing spans. The diagnostic is item-wide rather than pointing to a single conflicting pair.

## Test/build signals
UI tests should cover mixed doc and normal attributes, same-source filtering, macro exclusions, and non-conflicting all-inner/all-outer attributes.
