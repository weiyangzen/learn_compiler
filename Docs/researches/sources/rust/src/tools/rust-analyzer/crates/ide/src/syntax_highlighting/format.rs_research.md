# Research: sources/rust/src/tools/rust-analyzer/crates/ide/src/syntax_highlighting/format.rs

## Purpose

This file highlights format string internals and named format arguments used by format-like macros.

## Important APIs/data structures

- `highlight_format_string` is the public helper for the parent module.
- `highlight_format_specifier` maps lexical `FormatSpecifier` variants to `HlTag`s.
- Format identifiers can be highlighted as local symbols, numeric portions as numeric literals, escapes as escape sequences, and punctuation/flags as format specifiers.

## Control flow

If the expanded string is recognized as a format string, the function lexes specifiers from the original string and adds highlight ranges relative to the original string token start. If it is not a plain format string, it asks semantics for `as_format_args_parts`; resolved parts are converted to definitions and highlighted semantically with `highlight_def`.

## Dependencies

The file depends on `ide_db::syntax_helpers::format_string`, HIR semantics, `Definition`, `SymbolKind`, edition-aware display context, `Highlights`, `HlRange`, and `highlight::highlight_def`.

## Integration points

`syntax_highlighting.rs` calls this from string injection before escape highlighting. The semantic branch shares the same definition-highlighting path as ordinary names, so named format arguments inherit library/public/deprecated and symbol-kind modifiers when resolved.

## Risks

The file contains a FIXME noting that lexical format-specifier handling should be replaced with newer HIR information. Range mapping uses the original string token even when checking the expanded string, so macro expansion and raw-string cases need careful alignment. The fallback semantic path only adds ranges for successfully resolved parts.

## Test/build signals

There are no in-file tests. Behavior is exercised through the parent syntax-highlighting tests and compile-time coupling to the format-string helper API.
