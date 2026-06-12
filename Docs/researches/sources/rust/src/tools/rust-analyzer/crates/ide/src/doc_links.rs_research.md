# Research: sources/rust/src/tools/rust-analyzer/crates/ide/src/doc_links.rs

## Purpose
This module extracts, resolves, rewrites, removes, and opens Rust documentation links, including Rust intra-doc links and rustdoc-style web/local URLs.

## Important APIs/Data Structures
- `DocumentationLinks` holds optional web and local documentation URLs.
- `rewrite_links` rewrites markdown links to resolved rustdoc URLs.
- `remove_links` strips non-web markdown links while preserving inline web links.
- `external_docs` resolves the symbol at a position and returns docs URLs.
- `extract_definitions_from_docs` returns doc-link ranges, link text, and optional namespace.
- `resolve_doc_path_for_def` dispatches intra-doc path resolution across supported `Definition` kinds.
- `DocCommentToken` maps cursor positions in original doc comments or `#[doc = "..."]` strings back through macro-expanded docs.

## Control Flow
Markdown is parsed with `pulldown_cmark` and unknown references cloned by `broken_link_clone_cb`. `rewrite_links` maps each link event: existing URLs are left inline, intra-doc links are parsed and resolved, rustdoc path links are rebased, and unresolved links are preserved. `external_docs` classifies the syntax token under the cursor, maps it to a `Definition`, derives rustdoc filename/fragment and crate base URLs, and returns web/local links.

## Dependencies
The module depends on markdown parsers/renderers, `url`, HIR docs and definitions, crate-origin metadata, `toolchain_channel`, syntax token/AST matching, and the sibling `intra_doc_links` parser.

## Integration Points
It powers editor "Open Docs", hover/doc rendering link rewriting, intra-doc link navigation, and tests in `doc_links/tests.rs`. It also reflects rustdoc URL conventions for ADTs, traits, assoc items, fields, variants, modules, macros, builtin types, local crates, library crates, and language crates.

## Risks
Rustdoc URL formats and crate origin metadata are approximated in several cases; comments note known issues such as enum variant canonical paths and fallback docs.rs URLs for local crates. Range mapping for doc comments in macros and inner docs is complex. Markdown event rewriting must preserve link text and avoid corrupting reference-style links.

## Test/Build Signals
The sibling tests cover external docs URLs, local target/sysroot URLs, intra-doc link resolution, html root URLs, associated items, fields, modules, and rewrite behavior. Focused signal: `cargo test -p ide doc_links`.
