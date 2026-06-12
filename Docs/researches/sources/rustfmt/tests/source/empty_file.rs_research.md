# Research: sources/rustfmt/tests/source/empty_file.rs

## Purpose

This empty-file fixture verifies that rustfmt accepts and preserves an empty Rust source without adding synthetic content.

## Important APIs and Data Structures

There are no APIs or data structures; the absence of tokens is the test surface.

## Control Flow

The rustfmt test harness reads this source fixture, parses the Rust syntax where possible, applies the active configuration, emits formatted output, and compares it with the matching target fixture.

## Dependencies

The fixture depends on the rustfmt parser and pretty-printer. Most identifiers are syntactic inputs for formatting tests rather than linked dependencies.

## Integration Points

It integrates with rustfmt source/target comparison tests under `sources/rustfmt/tests/source` and contributes coverage for empty-file handling.

## Risks

Key risks are normalizing intentionally awkward whitespace so the fixture no longer tests the intended edge case.

## Test and Build Signals

The main signal is that rustfmt completes with empty output and no parse or formatting panic.
