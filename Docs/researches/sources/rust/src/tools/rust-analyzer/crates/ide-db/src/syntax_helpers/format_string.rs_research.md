# Research: sources/rust/src/tools/rust-analyzer/crates/ide-db/src/syntax_helpers/format_string.rs

## Purpose

`format_string.rs` contains syntax-level helpers for recognizing and tokenizing format strings used by the `format_args!` macro family. It supports IDE features that need to highlight or reason about pieces of a format string literal before or alongside HIR-based format information.

## Important APIs and Data Structures

`is_format_string(&ast::String) -> bool` checks whether a string literal is the template expression of an `ast::FormatArgsExpr`. `FormatSpecifier` enumerates token categories inside a format string: braces, integer and identifier parameters, colon, fill/align/sign flags, `#`, zero, `$`, `.`, `*`, `?`, and escaped brace pairs. `lex_format_specifiers` accepts a string literal and callback, emitting `TextRange` plus `FormatSpecifier` for recognized pieces.

## Control Flow

`is_format_string` walks from string token to literal to `FormatArgsExpr` and confirms the literal is the format template. `lex_format_specifiers` obtains escaped character ranges from the string token, filters invalid escapes, and scans with a peekable iterator. On `{`, it distinguishes escaped `{{` from real placeholders, emits opening braces, optional positional or named parameter, optional format options after `:`, optional fill/align, sign, alternate, zero, width, precision, and type components, then emits close braces when found. On `}}`, it emits an escape range.

## Dependencies

The module depends only on `syntax` AST/token/range APIs, especially `ast::String`, `ast::IsString::escaped_char_ranges`, `ast::Literal`, and `ast::FormatArgsExpr`.

## Integration Points

It is used by IDE syntax helpers for highlighting and analysis of `format_args!`, `format!`, `println!`, and related macros after macro-aware lowering represents them as `FormatArgsExpr`. Its emitted ranges are suitable for semantic highlighting or assist logic that needs local ranges inside the source string token.

## Risks

The lexer is a hand-written approximation of Rust formatting syntax and has FIXME notes suggesting eventual replacement by `rustc_format_parse`. It can miss unusual or future format grammar, and it intentionally has known limitations around concatenated strings such as `concat!("{", "}")`. Unicode identifier handling is partly based on `is_alphabetic`, while integer parsing is ASCII-only.

## Test and Build Signals

There are no local tests in this file. Signals should come from semantic-highlighting and format-string feature tests, plus successful compilation. Good coverage should include escaped braces, positional and named arguments, width and precision forms, fill/align/sign flags, debug `?`, and malformed or partially typed format strings.
