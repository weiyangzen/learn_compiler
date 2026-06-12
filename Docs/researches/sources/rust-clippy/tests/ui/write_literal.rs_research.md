# Research: sources/rust-clippy/tests/ui/write_literal.rs

## Purpose
Checks warnings when string, char, or raw literals are passed as formatting arguments that should be folded into the format string.

## Important APIs/Data Structures
Primary lint: `clippy::write_literal`. Uses `write!`, `writeln!`, `std::io::Write`, positional and named format arguments, raw strings, escapes, and precision/width parameters.

## Control Flow
`main`, `escaping`, and issue functions mix acceptable dynamic formatting with marked literal arguments, including reordered positional arguments and complex raw string escaping.

## Dependencies
Depends on Rust format-args parsing and `std::io::Write` macro expansion.

## Integration Points
Validates rewrite logic for escaping, named/positional format slots, raw string delimiters, and format parameter indices.

## Risks
Bad suggestions can misescape braces, backslashes, quotes, or reorder format parameters incorrectly.

## Test/Build Signals
UI comments mark expected diagnostics; unmarked valid formatting must remain clean.
