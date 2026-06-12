# Research: sources/rust/src/tools/rust-analyzer/crates/syntax-bridge/src/lib.rs

## Purpose
This file is the main implementation of conversions between rust-analyzer `SyntaxNode` trees and `tt::TokenTree` subtrees. It also parses token trees back into syntax nodes while preserving a `SpanMap`.

## Important APIs/Data Structures
Public entry points include `syntax_node_to_token_tree`, `syntax_node_to_token_tree_modified`, `token_tree_to_syntax_node`, `parse_to_token_tree`, `parse_to_token_tree_static_span`, `desugar_doc_comment_text`, and the exported `TopEntryPoint`. `SpanMapper` abstracts span lookup from syntax text ranges, and `DocCommentDesugarMode` selects macro-by-example raw-string desugaring or proc-macro string desugaring.

Internal conversion uses `TokenConverter` and `SrcToken` traits to share logic between lexer-backed raw converters and syntax-tree-backed converters. `Converter` walks syntax preorder, supports appended and removed elements, and emits `SynToken` values. `TtTreeSink` consumes parser events and token-tree cursors to rebuild a `Parse<SyntaxNode>` plus `SpanMap`.

## Control Flow
Syntax-to-token-tree conversion starts by constructing a converter and then calling `convert_tokens`. That loop bumps tokens, handles existing synthetic leaves, opens and closes delimiter subtrees, converts punctuation with joint spacing, lowers identifiers and literals, splits lifetime identifiers into apostrophe plus ident, and desugars doc comments into `#[doc = ...]` or `#![doc = ...]` token trees.

Token-tree-to-syntax conversion strips invisible delimiters, lowers token trees to `parser::Input`, parses with the selected top entry point, and replays parser steps into `TtTreeSink`. The sink emits syntax nodes, tokens, parser errors, delimiter text, float-split special cases, spacing whitespace between adjacent alone punctuation, and span-map entries.

## Dependencies
This file depends on `intern::Symbol`, `rustc_hash` maps/sets, `span` types, `stdx` helpers, `syntax` AST and tree APIs, `parser`, and `tt`. It conditionally enables `rustc_private` and imports `rustc_driver` under `in-rust-tree`.

## Integration Points
The file is the bridge for macro expansion and parsing boundaries: syntax trees become token trees for macro systems, and token-tree output becomes parser input and syntax trees again. `syntax_node_to_token_tree_modified` provides integration hooks for callers that need to inject or hide tokens during traversal. `dummy_test_span_utils` supports tests where exact span provenance does not matter.

## Risks
Delimiter recovery silently closes missing inner subtrees with call-site spans, so malformed syntax can produce best-effort token trees without explicit error reporting. Punctuation splitting assumes ASCII single-character punctuation after syntax token decomposition. Span merging is intentionally approximate when contexts or anchors differ. Doc-comment desugaring differs by mode, so using the wrong mode can change macro-observable literal spelling.

## Test/Build Signals
The crate-level tests in `syntax-bridge/src/tests.rs` check punctuation spacing, and inline consumers exercise token-tree roundtrips. Build signals include successful compilation against `parser`, `syntax`, `tt`, and `span`, especially under the optional `in-rust-tree` feature.
