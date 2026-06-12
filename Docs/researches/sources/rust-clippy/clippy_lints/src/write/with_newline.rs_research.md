# Research: sources/rust-clippy/clippy_lints/src/write/with_newline.rs

## Purpose

`write/with_newline.rs` provides helper logic for `PRINT_WITH_NEWLINE` and `WRITE_WITH_NEWLINE`. It detects `print!` and `write!` calls whose format string ends in a single newline and suggests the corresponding `println!` or `writeln!` form.

## Important APIs and Data Structures

- `check()` receives `FormatArgs`, macro-call metadata, and macro name.
- It examines the last `FormatArgsPiece` and counts vertical whitespace across literal pieces.
- It chooses print or write lint based on macro name.

## Control Flow

If the last literal ends in `\n` and the whole template contains exactly one vertical whitespace character, the helper emits a lint. For `write!`, it expands the format string span past the previous comma. It then suggests renaming the macro to `println`/`writeln` and either removing a pure `"\n"` format string or deleting the trailing `\n` escape from a string literal.

## Dependencies

The helper depends on Clippy macro metadata and source range helpers, AST format-args pieces, span manipulation with `BytePos`, and parent-module lint declarations.

## Integration Points

It is called by `write/mod.rs` for `print`, `eprint`, and `write` macros after original format arguments are found.

## Risks

The helper intentionally ignores format strings with other vertical whitespace to avoid semantic changes. Suggestions require source text ending in the exact escaped newline form. Raw strings or unusual formatting can prevent an auto-fix.

## Test and Build Signals

Tests should cover `print!("\n")`, `print!("x\n")`, `write!(buf, "\n")`, `write!(buf, "x\n")`, internal newlines, raw strings, placeholders plus newline, and macro expansion cases. Build signals include format-args and source span API compatibility.
