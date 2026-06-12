# Research: sources/rust/src/tools/rustfmt/tests/writemode/source/stdin.rs

## Purpose

This fixture provides tiny malformed-spacing input for rustfmt stdin-mode writemode tests. It verifies that rustfmt can format content received from standard input and report/write the result consistently.

## Important APIs and Data Structures

Important constructs are two function definitions with odd line breaks and spacing. There are no real APIs or data structures beyond the Rust item syntax rustfmt must parse.

## Control Flow

The writemode test feeds this source through rustfmt's stdin path, formats the function headers and blocks, and compares the expected output behavior. The functions are placeholders.

## Dependencies

Dependencies are rustfmt's stdin input handling, parser, formatter, and writemode harness. The file has no external crate dependencies.

## Integration Points

It integrates with rustfmt tests that specifically exercise non-file input. That makes it useful for guarding CLI behavior that differs from formatting a path on disk.

## Risks

The risk is adding file-specific assumptions or directives that stop the fixture from representing plain stdin input. Small whitespace changes can alter expected output.

## Test and Build Signals

The signal is the rustfmt stdin writemode test. A successful test confirms the stdin path and formatting output remain aligned.
