# Research: sources/rust-clippy/clippy_lints/src/empty_line_after.rs

**Purpose:** Implements `EMPTY_LINE_AFTER_DOC_COMMENTS` and `EMPTY_LINE_AFTER_OUTER_ATTR`, detecting blank lines between outer docs/attributes and the item they apply to.

**Important APIs/Data Structures:** `EmptyLineAfter` maintains an item stack of `ItemInfo`. `Stop` represents an attribute or doc comment with source-line bounds. `Gap` represents empty lines between chunks of stops. The pass uses tokenization, source text spans, `InnerSpan`, and multipart suggestions.

**Control Flow:** The pass pushes crate/module/item context, converts outer attributes and doc comments into `Stop`s, appends a synthetic stop for the item itself, and finds line gaps between adjacent stop chunks. `Gap::new` tokenizes the source between stops, recording empty-line spans and intervening regular comments. `check_gaps` chooses the lint kind, labels the target item, suggests removing blank lines, optionally suggests commenting out stale docs, converting to inner attrs/docs for first module/crate items, or inserting `///` into empty doc lines.

**Dependencies:** Uses rustc AST attributes/items, lexer token kinds, source map helpers, `itertools`, and Clippy source/diagnostic utilities.

**Integration Points:** Runs as an early pass over crate, item, impl item, and trait item hooks. It tracks parent module/crate first-item relationships to offer inner-attribute suggestions.

**Risks:** Correctness depends on source text availability and line accounting. Macro/generated attrs, cfg-attr-like tokens, and unusual comments are conservatively skipped. Suggestion applicability is mostly `MaybeIncorrect`.

**Test/Build Signals:** Tests should cover doc comments, block docs, attributes, multiline attributes, regular comments in gaps, first item in module/crate, outer-attr-only cases, macro expansions, and markdown-intended blank doc lines.
