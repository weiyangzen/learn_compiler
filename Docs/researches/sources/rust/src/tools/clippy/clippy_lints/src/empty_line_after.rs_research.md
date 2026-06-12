# Research: sources/rust/src/tools/clippy/clippy_lints/src/empty_line_after.rs

## Purpose
This module implements `EMPTY_LINE_AFTER_DOC_COMMENTS` and `EMPTY_LINE_AFTER_OUTER_ATTR`, suspicious lints for blank lines separating outer doc comments or attributes from the item they apply to.

## Important APIs/Data Structures
`EmptyLineAfter` is an `EarlyLintPass` with an `items: Vec<ItemInfo>` stack tracking the current crate/module/item context. `Stop` represents an outer attribute or doc comment with source line positions. `Gap` represents empty-line ranges between chunks of stops and tracks whether ordinary comments appear in the gap.

## Control Flow
`check_item_kind` pushes item context, collects outer non-expansion attributes as stops, adds a fake stop for the item itself, then finds line gaps between adjacent stops. `Gap::new` tokenizes the raw gap text and records empty lines while rejecting unexpected tokens. `check_gaps` emits the appropriate lint, labels the target item, and offers suggestions to remove blank lines, comment out stale docs, convert to inner attrs/docs when the target is the first module/crate item, or include blank lines inside line doc comments.

## Dependencies
The pass depends on rustc AST item/attribute metadata, source-map line lookup, `rustc_lexer` token kinds, Clippy tokenization and span text helpers, itertools utilities, and diagnostic multipart suggestions.

## Integration Points
It runs early because it needs raw source layout around attributes and comments. It integrates with crate/module nesting to suggest inner attributes only when the affected item is the first item in the parent module or crate.

## Risks
This lint is span- and text-sensitive. Macro expansions, cfg-attr output, multiline attributes, block doc comments, ordinary comments between docs, and first-item module semantics all require careful handling to avoid wrong suggestions.

## Test/Build Signals
Tests should cover doc comments, block docs, outer attributes, multiple blank lines, ordinary comments between stops, first item in crate/module conversion to inner syntax, attributes that cannot be inner, macro/cfg-generated spans, impl/trait items, and markdown blank-line preservation in line docs.
