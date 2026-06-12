# Research: sources/rust/src/tools/clippy/clippy_lints/src/explicit_write.rs

## Purpose
Implements `EXPLICIT_WRITE`, suggesting `print!`, `println!`, `eprint!`, or `eprintln!` instead of `write!`/`writeln!` to stdout/stderr followed by `.unwrap()`.

## Important APIs/Data Structures
`ExplicitWrite` stores `FormatArgsStorage`. `look_in_block` unwraps macro-expansion block patterns shaped like `{ let result = expr; result }`.

## Control Flow
`check_expr` matches `.unwrap()` around a `write_fmt` call on `stdout()` or `stderr()`. It retrieves the format arguments, skips tests to preserve libtest capture behavior, detects whether the source macro was `write!` or `writeln!`, and suggests the corresponding print macro with the captured inputs.

## Dependencies
Uses Clippy macro utilities, diagnostic names for `io_stdout`/`io_stderr`, HIR block/path analysis, `is_expn_of`, test detection, and snippet extraction.

## Integration Points
Runs on late expression traversal and relies on shared format-argument collection used by other formatting lints.

## Risks
Only unwrap patterns are handled. Suggestions depend on macro expansion shapes and may miss manually written `write_fmt`.

## Test/Build Signals
Tests should cover stdout/stderr, `write!` and `writeln!`, direct `write_fmt`, block-expanded macro shape, test-context suppression, non-unwrap uses, and applicability of format input spans.
