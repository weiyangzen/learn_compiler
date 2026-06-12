# Research: sources/rust/compiler/rustc_parse/src/lexer/unicode_chars.rs

## Purpose

This file detects Unicode confusable characters that visually resemble ASCII Rust syntax and offers substitutions. It helps the lexer recover from source containing typographic quotes, non-ASCII spaces, fullwidth punctuation, dash variants, and other homoglyphs that would otherwise produce confusing tokenization errors.

## Important APIs and Data Structures

- `UNICODE_ARRAY: &[(char, &str, &str)]` maps a confusable Unicode character to a Unicode character name and an ASCII replacement string.
- `ASCII_ARRAY: &[(&str, &str, Option<token::TokenKind>)]` maps an ASCII replacement string to a display name and, where possible, the token kind that can be substituted into the lexer stream.
- `check_for_substitution(lexer, pos, ch, count)` returns `(Option<TokenKind>, Option<TokenSubstitution>)` for a repeated confusable character sequence.
- `peek_delimited(text, from_ch, to_ch)` detects directed quote pairs and extracts the quoted interior for a specialized suggestion.
- `TokenSubstitution` variants include directed-quote suggestions and generic substitution suggestions.

## Control Flow

`check_for_substitution` first searches `UNICODE_ARRAY` for the encountered character. If absent, it returns no token and no diagnostic substitution. If present, it computes a root-context span from the byte position and repeated character count, then looks up the ASCII replacement in `ASCII_ARRAY`.

When an ASCII mapping has a token kind, the lexer may use that token kind for recovery. Regardless of token availability, the function constructs a `TokenSubstitution` diagnostic. Directed double quotes receive special handling: if the source slice at the current position starts with `“` and contains a matching `”`, the suggestion replaces the whole quoted range with regular ASCII quotes around the same interior. Other confusables suggest repeating the ASCII replacement `count` times.

If `UNICODE_ARRAY` names an ASCII replacement missing from `ASCII_ARRAY`, the function emits a span bug through the lexer diagnostic context. This makes the two tables a checked pair at runtime.

## Dependencies

- `super::Lexer` is needed for source access, byte-position indexing, and diagnostic context.
- `crate::errors::TokenSubstitution` defines the structured diagnostic payload.
- `crate::token` and `rustc_ast::token` supply token kinds for recoverable substitutions.
- `rustc_span::{BytePos, Pos, Span, kw}` builds spans and the underscore identifier token.

## Integration Points

The lexer can call `check_for_substitution` when it encounters a Unicode character that does not fit normal Rust token rules. The returned token kind allows parsing to continue for recoverable punctuation, while `TokenSubstitution` feeds diagnostics explaining the Unicode character and the ASCII equivalent. This module also supports lexer diagnostics for smart quotes by producing whole-string quote replacement suggestions.

## Risks

- The mapping tables are large and manually curated; incorrect names, duplicate entries, or missing ASCII entries can lead to poor suggestions or internal span bugs.
- Some substitutions are intentionally not recoverable as tokens, such as quote and backslash cases. Treating them as tokens after literals are lexed could produce misleading recovery.
- Compound replacements such as `==` require explicit token support because literals and compound operators are already processed at this stage.
- Directed quote detection scans the source slice for a closing delimiter without parsing nesting, so it is a user-facing heuristic rather than a language parser.

## Test and Build Signals

There are no local tests in this file. Build signals include successful construction of token constants such as `OpenParen`, `EqEq`, and the underscore identifier. UI tests should exercise fullwidth punctuation, Unicode spaces, smart quotes, repeated confusable characters, recoverable token substitutions, unrecoverable quote substitutions, and the special directed-quote replacement.
