# Research: sources/rust-clippy/tests/ui/write_with_newline.rs

## Purpose
Verifies that `write!` calls ending in a single newline are linted in favor of `writeln!`.

## Important APIs/Data Structures
Primary lint: `clippy::write_with_newline`. Uses `write!`, `writeln!`, `std::io::Write`, escaped newline strings, raw strings, CRLF cases, and macro-generated format strings.

## Control Flow
`main` lists failing newline-at-end cases, then controls for no newline, internal or multiple newlines, `writeln!`, CRLF, and macro-generated strings.

## Dependencies
Depends on format literal parsing and macro span tracking.

## Integration Points
Checks newline classification across cooked/raw literals and escape sequences.

## Risks
Suggestions must not alter CRLF behavior, internal newlines, or macro-generated format strings.

## Test/Build Signals
Expected `write_with_newline` diagnostics are annotated; comments note rustfix limitations.
