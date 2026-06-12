# Research: sources/rust/compiler/rustc_expand/src/proc_macro_server.rs

## Purpose
This file implements rustc's server side of the `rustc_proc_macro::bridge::server::Server` trait. It converts between rustc-internal token streams, spans, literals, diagnostics, and proc-macro bridge types so procedural macros can inspect, create, parse, and expand tokens while preserving enough compiler context for hygiene, dependency tracking, and diagnostics.

## Important APIs and Data Structures
The local `FromInternal<T>` and `ToInternal<T>` traits define conversion boundaries for delimiters, literal kinds, token trees, diagnostic levels, and token streams. `Rustc<'a, 'b>` holds the active `ExtCtxt`, def/call/mixed-site spans, the proc-macro defining crate, and a `rebased_spans` cache for recovered quoted spans. The `server::Server` implementation exposes token stream operations, span queries, source text lookup, environment and path dependency tracking, literal parsing, expression expansion, and symbol normalization.

Token conversion is centered on `TokenTree<TokenStream, Span, Symbol>`, `Group`, `Ident`, `Punct`, `Literal`, and rustc's `tokenstream::TokenTree`. Special cases include invisible delimiters from proc-macro/meta-variable origins, negative numeric literals split into hidden-joint minus plus literal tokens, doc comments lowered to `#[doc = "..."]`, and lifetimes represented as quote punctuation plus identifiers.

## Control Flow
Internal-to-bridge conversion iterates over each rustc token tree, flattens nested invisible metavariable groups, converts delimited groups directly, and decomposes operators into one or more `Punct` values with span slicing when possible. Bridge-to-internal conversion maps each bridge token tree back to one or two rustc token trees, inserting identifiers into `symbol_gallery` and using conservative spacing.

`Rustc::new` captures expansion-site span globals from `ExtCtxt`. The server methods then provide mostly direct operations: parse a literal with `new_parser_from_source_str`, parse a token stream from source with `source_str_to_stream`, pretty-print with `pprust`, parse and eagerly expand expressions in `ts_expand_expr`, and use source-map APIs for file, line, column, byte range, and snippet queries. Span recovery saves spans into proc-macro metadata and lazily rebases recovered spans to the current def-site context.

## Dependencies
The file depends on `rustc_ast`, `rustc_ast_pretty`, `rustc_parse`, `rustc_proc_macro`, `rustc_session`, `rustc_span`, `rustc_errors`, `rustc_data_structures::fx::FxHashMap`, `smallvec`, and `crate::base::ExtCtxt`. It relies heavily on rustc token, parser, source-map, hygiene, and expansion APIs.

## Integration Points
This is the main adapter used when rustc executes procedural macros through the proc-macro bridge. It integrates with macro expansion through `ExtCtxt`, dependency tracking via session dep-info sets, diagnostics through `Diag`, metadata span persistence through `save_proc_macro_span` and resolver span recovery, and eager expression expansion via `ecx.expander()`.

## Risks
Token spacing and invisible delimiter handling are compatibility-sensitive because proc macros observe token boundaries differently from rustc internals. Negative literal parsing, doc-comment lowering, and lifetime conversion can break macro behavior if token model assumptions change. `LitKind::ErrWithGuar` fabricates an `ErrorGuaranteed`, which is intentionally awkward but must remain contained. Span recovery currently loses original syntax context and rebases to def-site context, which can affect hygiene-sensitive macro output.

## Test/Build Signals
Strong signals are proc-macro UI tests covering token round trips, literal parsing errors, doc comments, lifetime tokens, negative literals, operator spacing, span source text, `Span::join`/subspan behavior, environment and path dependency tracking, and `proc_macro::TokenStream::expand_expr`. Build failures here usually indicate bridge trait, parser, source-map, token, or hygiene API drift.
