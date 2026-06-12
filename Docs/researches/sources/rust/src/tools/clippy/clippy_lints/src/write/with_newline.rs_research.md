# Research: sources/rust/src/tools/clippy/clippy_lints/src/write/with_newline.rs

## Purpose
This helper implements newline checks for `print!`, `eprint!`, and `write!` macros whose format strings end with a single newline, backing `PRINT_WITH_NEWLINE` and `WRITE_WITH_NEWLINE`.

## Important APIs/Data Structures
- `check` receives format args, macro call data, and the macro name.
- It selects the lint based on whether the macro is `write`.

## Control Flow
The checker inspects the final literal piece in the format template and only proceeds for a single trailing newline, avoiding cases with multiple newlines or non-literal endings. It suggests switching the macro name to `println`, `eprintln`, or `writeln` and removing the trailing newline from the format string, with comma/span handling for write-style receiver arguments.

## Dependencies
It uses Clippy diagnostics and source span helpers, macro metadata, rustc AST format pieces, byte-position operations, lint context/source maps, and parent lint constants.

## Integration Points
`write/mod.rs` delegates to this helper for non-newline print/write macros after resolving macro identity and retrieving `FormatArgs`.

## Risks
Suggestion spans are sensitive to raw strings, delimiter positions, and receiver arguments for `write!`. The helper must avoid altering strings with more than one trailing newline because `println!` would not preserve exact output.

## Test/Build Signals
Tests should cover `print!("x\n")`, `eprint!("x\n")`, `write!(buf, "x\n")`, multiple trailing newlines, non-literal endings, raw strings, and macro comments. Build signals include format-args span layout changes.
