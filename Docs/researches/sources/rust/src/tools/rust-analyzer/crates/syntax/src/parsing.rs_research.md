# Research: sources/rust/src/tools/rust-analyzer/crates/syntax/src/parsing.rs

## Purpose
Bridges source text to a rowan green tree by lexing with the parser crate, invoking a parser entry point, and converting parser/trivia steps into `SyntaxTreeBuilder` operations.

## Important APIs/data structures
`parse_text` parses a full source file. `parse_text_at` parses with an arbitrary `parser::TopEntryPoint`. `build_tree` consumes `parser::LexedStr` plus `parser::Output` and returns `(GreenNode, Vec<SyntaxError>, bool)`.

## Control flow
Text is lexed into `LexedStr`, converted to parser input, parsed, and passed to `build_tree`. `build_tree` intersperses trivia and handles `StrStep::Token`, `Enter`, `Exit`, and `Error`; lexer errors are appended after builder completion with converted ranges.

## Dependencies
Depends on `parser::LexedStr`, `parser::TopEntryPoint`, `parser::Output`, local `SyntaxTreeBuilder`, `SyntaxError`, `GreenNode`, and `rowan::TextRange`.

## Integration points
`lib.rs` uses this module for full source and expression parsing. `parsing/reparsing.rs` reuses `build_tree` so incremental fragments produce the same green-tree and diagnostic representation as full parsing.

## Risks
Range conversions unwrap and assume lexer ranges fit `TextSize`. Validation is outside this module, so direct users of `(GreenNode, Vec<SyntaxError>)` do not get validation diagnostics unless they go through `Parse::errors`.

## Test/build signals
Syntax integration tests parse smoke input, validation fixtures, parser fuzz failures, reparse fuzz failures, and self-hosting rust-analyzer sources.
