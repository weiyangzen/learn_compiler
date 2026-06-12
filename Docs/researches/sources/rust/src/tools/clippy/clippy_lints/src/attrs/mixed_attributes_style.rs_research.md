# Research: sources/rust/src/tools/clippy/clippy_lints/src/attrs/mixed_attributes_style.rs

## Purpose
This helper implements `MIXED_ATTRIBUTES_STYLE`, warning when an item mixes inner and outer attributes of the same kind.

## Important APIs/Data Structures
`SimpleAttrKind` normalizes attributes into `Doc` or `Normal(Vec<Symbol>)`. `check(cx, item_span, attrs)` stores seen inner and outer kinds in `FxHashSet`s.

## Control Flow
The checker ignores expanded attributes and attributes from a different source file than the item. It converts each attribute kind and reports once it sees the same kind on both inner and outer sides. `lint_mixed_attrs` spans from the first to last non-expanded attribute.

## Dependencies
It depends on parent lint constants, Clippy diagnostics, rustc AST attributes, `FxHashSet`, early lint context, source map APIs, spans, symbols, and `Arc`.

## Integration Points
`attrs/mod.rs` calls it for early AST items in the post-expansion pass.

## Risks
Source-file filtering is needed for macro/inclusion hygiene but can skip edge cases. Equality for normal attributes is based on path symbols, not full arguments.

## Test/Build Signals
Tests should cover mixed doc comments, mixed normal attributes, different arguments with same path, macro/included attributes, and non-mixed inner/outer usage.
