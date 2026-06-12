# Research: sources/rust/src/tools/rust-analyzer/crates/syntax-bridge/src/to_parser_input.rs

## Purpose
This file lowers macro token-tree buffers into `parser::Input`, translating token-tree leaves and delimiters into `SyntaxKind` tokens with edition information.

## Important APIs/Data Structures
The public API is `to_parser_input(buffer, span_to_edition) -> parser::Input`. It uses a `FxHashMap<SyntaxContext, Edition>` cache so repeated syntax contexts do not repeatedly call the supplied edition mapper.

## Control Flow
The function iterates a `tt::TokenTreesView` cursor until EOF. Apostrophe punctuation followed by an ident is combined into `LIFETIME_IDENT`. Literals are mapped by `tt::LitKind`, identifiers are classified as underscore, lifetime-looking text, raw identifiers, strict keywords, contextual keywords, or ordinary identifiers, and punctuation maps through `SyntaxKind::from_char`. Joint punctuation calls `res.was_joint()`. Subtree boundaries emit opening and closing delimiter tokens unless the delimiter is invisible.

## Dependencies
The file depends on `rustc_hash::FxHashMap`, `span::{Edition, SyntaxContext}`, `syntax::{SyntaxKind, T}`, `parser::Input`, and token-tree view/cursor/leaf types.

## Integration Points
`token_tree_to_syntax_node` calls this function before invoking the parser. The jointness information it records is consumed by parser logic, including float literal splitting for field access. The span-to-edition callback connects macro expansion contexts to edition-sensitive keyword parsing.

## Risks
The lifetime path panics if an apostrophe is not followed by an identifier, so callers must provide token trees that obey the bridge's lifetime representation. Unknown punctuation also panics. Incorrect edition mapping can misclassify contextual or strict keywords.

## Test/Build Signals
There are no inline tests here, but `syntax-bridge` parser roundtrips and punctuation-spacing tests indirectly exercise this lowering. Build signals include successful type alignment with `parser::Input`, `tt`, and `span` APIs.
