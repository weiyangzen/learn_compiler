# Research: sources/rust/src/tools/rust-analyzer/crates/parser/src/lib.rs

## Purpose
Crate root for rust-analyzer's Rust parser, exporting the public parse APIs, lexer shortcut types, syntax kinds, and reparser facade.

## Important APIs/Data Structures
`TopEntryPoint`, `PrefixEntryPoint`, `Reparser`, `is_rust_whitespace`, and public exports `Input`, `LexedStr`, `Output`, `Step`, `StrStep`, `SyntaxKind`, and `Edition`.

## Control Flow
Entry-point `parse` methods choose a grammar function, create a `Parser`, run grammar, finish into events/errors, and process them into `Output`. Debug builds assert a single balanced root for top-level parses.

## Dependencies
Wires internal modules `event`, `frontmatter`, `grammar`, `input`, `lexed_str`, `output`, `parser`, `shortcuts`, `syntax_kind`, and `token_set`; selects `rustc_lexer` differently for in-tree and out-of-tree builds.

## Integration Points
This is the public boundary used by syntax parsing, macro expansion parsing, tests, and incremental reparsing of braced blocks.

## Risks
Adding an entry point requires matching grammar support and snapshot tests. Top-level balance assertions can expose event-processing bugs that prefix parsing may not catch.

## Test/Build Signals
Covered by `top_entries.rs`, `prefix_entries.rs`, generated fixture runner tests, and crate-level parser/lexer snapshot tests.
