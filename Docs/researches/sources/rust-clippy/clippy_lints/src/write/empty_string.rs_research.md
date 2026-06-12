# Research: sources/rust-clippy/clippy_lints/src/write/empty_string.rs

## Purpose

`write/empty_string.rs` provides helper logic for `PRINTLN_EMPTY_STRING` and `WRITELN_EMPTY_STRING`. It detects `println!("")` and `writeln!(target, "")` style macro calls whose format template is only a newline.

## Important APIs and Data Structures

- `check()` receives the late context, collected `FormatArgs`, macro call metadata, and macro name.
- It selects the print or write lint based on whether the macro name is `writeln`.
- It uses format template pieces to detect the empty-string newline case.

## Control Flow

If the template consists solely of `FormatArgsPiece::Literal("\n")`, the helper emits the appropriate lint. When the macro span has no comments, it locates the closing delimiter and removes the empty format string, expanding over the previous comma for `writeln!`. With comments present, it avoids an auto-fix and instead notes the format string span.

## Dependencies

The helper depends on Clippy macro metadata, source span utilities, comment extraction, format-args AST structures, and write-module lint statics.

## Integration Points

It is called from `write/mod.rs` after the main pass identifies `println`, `eprintln`, or `writeln` macro calls and retrieves original `FormatArgs`.

## Risks

Delimiter and comma span calculations are syntax-sensitive. Comments disable machine fixes to avoid deleting user text. The helper assumes format-args storage correctly maps the macro call to the original format string.

## Test and Build Signals

Tests should cover `println!("")`, `eprintln!("")`, `writeln!(buf, "")`, comments inside macro calls, different delimiters, and macro-expanded format arguments. Build signals include `FormatArgsPiece` and source utility API compatibility.
