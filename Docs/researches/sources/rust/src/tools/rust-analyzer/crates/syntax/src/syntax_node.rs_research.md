# Research: sources/rust/src/tools/rust-analyzer/crates/syntax/src/syntax_node.rs

## Purpose
Specializes rowan's concrete syntax tree to Rust and defines the builder used by parsing.

## Important APIs/data structures
`RustLanguage` implements `rowan::Language`. Type aliases expose Rust-specialized `SyntaxNode`, `SyntaxToken`, `SyntaxElement`, child iterators, and `PreorderWithTokens`. `SyntaxTreeBuilder` wraps `GreenNodeBuilder` plus accumulated `SyntaxError`s.

## Control flow
Parser event translation calls `token`, `start_node`, `finish_node`, and `error`. `finish_raw` returns green tree and errors; `finish` wraps them in `Parse<SyntaxNode>`.

## Dependencies
Uses rowan plus local `Parse`, `SyntaxError`, `SyntaxKind`, and `TextSize`.

## Integration points
`parsing::build_tree` is the direct builder client, and `lib.rs` re-exports the aliases for downstream users.

## Risks
Raw kind conversion assumes rowan numeric kinds map to valid `SyntaxKind`s. Debug block-structure validation is present but disabled.

## Test/build signals
All parser, validation, fuzz, and self-hosting syntax tests transitively exercise this builder.
