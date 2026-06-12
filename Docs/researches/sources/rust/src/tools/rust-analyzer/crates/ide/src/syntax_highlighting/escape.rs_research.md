# Research: sources/rust/src/tools/rust-analyzer/crates/ide/src/syntax_highlighting/escape.rs

## Purpose

This file adds nested syntax-highlighting ranges for escape sequences inside string, character, and byte literals.

## Important APIs/data structures

- `highlight_escape_string` works for any `IsString` token and marks valid or invalid backslash escapes.
- `highlight_escape_char` highlights a valid escaped character literal body.
- `highlight_escape_byte` highlights a valid escaped byte literal body.
- All helpers insert `HlRange` values into `Highlights`, respecting `HighlightConfig` through `add_with`.

## Control flow

For string-like literals, the code iterates `escaped_char_ranges`, checks that each piece starts with a backslash, and chooses `EscapeSequence` or `InvalidEscapeSequence` based on parse success. Character and byte literals first reject invalid literal values to avoid highlighting parser-confused junk; then they strip quotes/prefixes, require a leading backslash, calculate the inner range, and add an escape-sequence highlight.

## Dependencies

The file depends on syntax AST token traits (`IsString`, `Char`, `Byte`, `AstToken`), text ranges/sizes, `Highlights`, `HighlightConfig`, `HlRange`, and `HlTag`.

## Integration points

`syntax_highlighting.rs` calls these helpers from `string_injections` after identifying literal token kinds. Their ranges are nested inside broader string/char/byte literal highlights and later flattened by `Highlights`.

## Risks

Invalid char and byte literals deliberately do not emit invalid-escape highlights because the lexer/parser may not have reliable delimiters. String invalid escapes are marked, but only pieces beginning with `\` are considered. Range calculation depends on literal prefix and quote widths.

## Test/build signals

There are no in-file tests. The helpers are covered through the syntax-highlighting test module declared by the parent module and by compile-time checks against current syntax literal APIs.
