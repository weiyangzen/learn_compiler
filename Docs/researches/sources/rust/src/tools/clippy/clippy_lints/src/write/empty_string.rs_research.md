# Research: sources/rust/src/tools/clippy/clippy_lints/src/write/empty_string.rs

## Purpose
This file implements the empty-string checks for `println!("")`, `eprintln!("")`, and `writeln!(..., "")`, backing `PRINTLN_EMPTY_STRING` and `WRITELN_EMPTY_STRING`.

## Important APIs/Data Structures
- `check` receives the late context, collected `FormatArgs`, macro call metadata, and macro name.
- It distinguishes `writeln` from print-style macros to select the lint and comma-removal behavior.

## Control Flow
The function only lints when the format template is exactly a single newline literal. It emits a diagnostic on the whole macro call. If the macro span contains no comments, it computes a removal span from the format argument up to the closing delimiter, expanding past the previous comma for `writeln`; otherwise it emits only a note to remove the empty string.

## Dependencies
It uses Clippy diagnostics, macro metadata, source helpers for comments/snippets/comma expansion, rustc AST format pieces, `sym::LF`, and lint constants from the parent module.

## Integration Points
This helper is called by `write/mod.rs` for `println`, `eprintln`, and `writeln` macros after `FormatArgsCollector` has supplied the AST format arguments.

## Risks
The auto-fix depends on precise delimiter and comma span recovery. Comments disable machine suggestions to avoid deleting user comments.

## Test/Build Signals
Tests should cover `println!("")`, `eprintln!("")`, `writeln!(buf, "")`, comments inside macro calls, bracket/brace delimiters, and macros with other arguments. Build signals include format-args AST or source-span helper changes.
