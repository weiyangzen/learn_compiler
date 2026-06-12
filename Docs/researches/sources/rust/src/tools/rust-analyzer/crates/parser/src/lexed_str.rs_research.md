# Research: sources/rust/src/tools/rust-analyzer/crates/parser/src/lexed_str.rs

## Purpose
Provides text lexing into `LexedStr`, preserving trivia, byte offsets, token kinds, and lexer/literal diagnostic messages before conversion to parser `Input`.

## Important APIs/Data Structures
`LexedStr::new`, `single_token`, accessors for token text/ranges/starts/lengths, and `errors`. `Converter` maps `rustc_lexer::TokenKind` plus literal escape validation into parser `SyntaxKind` values.

## Control Flow
Construction handles shebang/frontmatter first, then repeatedly tokenizes the remaining text. Each rustc lexer token is converted, with literals delegated to `extend_literal`; EOF is appended as a sentinel start offset.

## Dependencies
Depends on `rustc_lexer`, `rustc_literal_escaper`, `frontmatter`, `Edition`, `SyntaxKind`, and the `T!` macro. It feeds `shortcuts::to_input` and the parser tests.

## Integration Points
Used by parser tests, callers parsing text, and single-token classification paths. It is intentionally not required by parser users that synthesize macro tokens directly.

## Risks
Literal error wording, edition-specific guarded string prefixes, raw string termination, frontmatter handling, and unknown-prefix recovery are snapshot-sensitive. Empty diagnostic strings are intentionally suppressed.

## Test/Build Signals
The `lex_ok` and `lex_err` tests compare every lexer fixture to expected textual output, including errors for unclosed strings/comments, empty exponents/ints, lifetime-number starts, byte/char escapes, and raw string forms.
