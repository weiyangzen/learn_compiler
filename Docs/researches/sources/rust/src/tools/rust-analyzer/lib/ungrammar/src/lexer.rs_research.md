# Research: sources/rust/src/tools/rust-analyzer/lib/ungrammar/src/lexer.rs

## Purpose
Tokenizes the ungrammar DSL into node identifiers, quoted token literals, punctuation markers, and source locations.

## Important APIs/data structures
`TokenKind` includes `Node(String)`, `Token(String)`, `Eq`, `Star`, `Pipe`, `QMark`, `Colon`, `LParen`, and `RParen`. `Token` pairs a kind with `Location { line, column }`. `tokenize` is the module entry point.

## Control flow
The lexer loops over input, skipping whitespace and line comments, then advances one token. Location is updated by consumed text, counting Unix newlines and character columns. Quoted tokens support escaping only backslash and apostrophe; identifiers accept ASCII letters and underscore.

## Dependencies
Uses crate-local `Result` and `bail!` from `error.rs`.

## Integration points
`Grammar::from_str` calls `lexer::tokenize` before parser lowering. Parser errors use token locations produced here.

## Risks
Only Unix-style line endings are accepted; carriage returns produce errors. Identifier syntax excludes digits and non-ASCII letters. Comment skipping handles one comment per loop pass, relying on the outer loop to continue.

## Test/build signals
No lexer-specific tests. The `lib.rs` smoke test over `ungrammar.ungram` covers successful tokenization of the bundled grammar.
