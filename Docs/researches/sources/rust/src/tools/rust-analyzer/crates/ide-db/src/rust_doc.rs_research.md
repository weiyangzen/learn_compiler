# Research: sources/rust/src/tools/rust-analyzer/crates/ide-db/src/rust_doc.rs

## Purpose
This file formats Rust documentation comments for IDE display, especially rustdoc-flavored code fences. It detects Rust code blocks, normalizes their fence language to `rust`, removes rustdoc-hidden lines, and unescapes doubled hash prefixes inside Rust code blocks.

## Important APIs/data structures
`is_rust_fence` classifies markdown fence headers. `format_docs` accepts `Documentation` and delegates to `format_docs_`. `RUSTDOC_FENCES` contains supported fence delimiters, backticks and tildes. `code_line_ignored_by_rustdoc` detects hidden rustdoc lines that are exactly `#`, `# `, or `#\t` after trimming.

## Control flow
`is_rust_fence` tokenizes the fence header on comma/space/tab and tracks Rust tags versus other tags. Rustdoc tags such as `ignore`, `no_run`, `compile_fail`, editions, and error codes are treated as Rust unless contradicted by non-Rust tags. `format_docs_` walks lines, toggles code-block state when a fence prefix is seen, normalizes Rust opening fences to ```rust, skips ignored lines inside Rust blocks, and changes leading `##` to `#` inside Rust blocks to mirror rustdoc escaping behavior.

## Dependencies
The module depends only on local `documentation::Documentation`.

## Integration points
Hover, completion documentation, and other IDE display paths can use `format_docs` before rendering markdown so rustdoc examples behave like users expect.

## Risks
Fence detection only checks line prefixes and toggles state; malformed markdown can confuse block state. The Rust-fence classifier is a stripped-down rustdoc copy, so it can drift from upstream rustdoc behavior. Only exact ignored-line patterns are removed.

## Test/build signals
The local test module covers Rust fence insertion, plain text and shell fences, rustdoc aliases, compile-fail error codes, hidden `#` lines, preserving comments outside Rust blocks, multiple code blocks, escaped double hashes, and non-Rust markdown headings.
