# Research: sources/rust/src/tools/rust-analyzer/crates/ide/src/doc_links/intra_doc_links.rs

## Purpose
This helper parses Rust intra-doc link namespace hints and strips those hints when rendering titles.

## Important APIs/Data Structures
- `TYPES`, `VALUES`, and `MACROS` define accepted namespace prefixes and suffixes.
- `parse_intra_doc_link` returns the cleaned link plus an optional `hir::Namespace`.
- `strip_prefixes_suffixes` removes namespace syntax without returning the namespace.

## Control Flow
Both functions trim or inspect the input for prefixes like `struct `, `fn@`, or `macro@`, and suffixes like `()` or `!`. Prefixes are accepted only when followed by a space or `@`, preventing accidental matches inside longer identifiers.

## Dependencies
The only semantic dependency is `hir::Namespace`. Tests use `expect-test`.

## Integration Points
`doc_links.rs` uses `parse_intra_doc_link` before resolving links and `strip_prefixes_suffixes` when rewriting shortcut/reference titles for namespace-qualified links.

## Risks
The parser is intentionally lightweight and string-based, so new rustdoc namespace syntax must be added explicitly. Prefix matching is order-sensitive across type, value, and macro namespaces.

## Test/Build Signals
The local test covers plain names, type prefixes, macro suffixes, and `fn@` value syntax. Focused signal: `cargo test -p ide doc_links::intra_doc_links`.
