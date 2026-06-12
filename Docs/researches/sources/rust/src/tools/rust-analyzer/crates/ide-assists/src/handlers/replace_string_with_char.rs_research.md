# Research: sources/rust/src/tools/rust-analyzer/crates/ide-assists/src/handlers/replace_string_with_char.rs

## Purpose
This handler provides two literal rewrites: `replace_string_with_char` converts a one-character string literal to a char literal, and `replace_char_with_string` converts a char literal to a string literal. It preserves literal suffixes where applicable and handles escaping for quotes.

## Important APIs/Data Structures
The entry points are `replace_string_with_char(acc, ctx)` and `replace_char_with_string(acc, ctx)`. The code uses token-level syntax APIs: `ast::String`, `AstToken`, `IsString`, token kinds `STRING` and `CHAR`, `TextRange`, `TextSize`, and local utility `string_suffix`.

## Control Flow
For strings, the assist finds a `STRING` token, parses its value with `token.value()`, and requires exactly one Unicode scalar value. It obtains quote offsets, computes the range of the closing quote excluding any suffix, replaces both quotes with single quotes, and inserts a backslash if the unquoted text is a single quote.

For chars, the assist finds a `CHAR` token and replaces the surrounding single quotes with double quotes. A special case for the char literal containing a double quote rewrites the whole literal as an escaped string. Literal suffix text is detected and left outside the replaced closing delimiter.

## Dependencies
The handler is mostly syntax-token based and does not depend on semantic analysis. It depends on `ast::String` parsing to reject multi-character string literals and on `string_suffix` to avoid corrupting suffixed literals.

## Integration Points
Both assists register as refactor rewrites and apply direct text edits rather than AST replacements. They run inside normal rust-analyzer assist infrastructure and can operate within macro input because they only need token ranges.

## Risks
Literal escaping is the main risk. Raw strings, Unicode escapes, multi-byte characters, newlines, quotes, and suffixes all have edge cases. The string-to-char rewrite only checks the parsed value length, so the textual representation may be more complicated than the resulting simple delimiter swap. The char-to-string special case for `'"'` avoids generating an invalid string.

## Test/Build Signals
Tests cover one-character strings, suffixed literals, multi-byte characters, rejection of multiple characters, macro contexts, newlines, Unicode escapes, raw strings, char-to-string conversion, embedded quotes, escaped quotes, and suffix handling.
