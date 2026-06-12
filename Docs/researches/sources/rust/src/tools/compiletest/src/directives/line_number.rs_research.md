# Research: sources/rust/src/tools/compiletest/src/directives/line_number.rs

## Purpose

`line_number.rs` provides a small line-number wrapper used in directive diagnostics and synthetic directives.

## Important APIs and Data Structures

- `LineNumber(usize)` stores a one-based source line number.
- `LineNumber::ZERO` represents no concrete source line, used for implied directives.
- `LineNumber::enumerate()` returns an unbounded one-based iterator.
- `Display` prints the underlying number.

## Control Flow

File scanning zips `LineNumber::enumerate()` with source lines. Implied directives created by `iter_directives()` use `LineNumber::ZERO`.

## Dependencies

The file only depends on standard formatting traits.

## Integration Points

`file.rs`, `line.rs`, `directives.rs`, and tests use this wrapper for directive location reporting.

## Risks

`ZERO` prints as `0`, so callers must understand it means synthetic/no source line. The type does not expose arithmetic, preventing most accidental line adjustments in directive parsing.

## Test and Build Signals

Compiletest directive diagnostics should report one-based line numbers for real files. Synthetic implied directives should not panic or require a real line.
