# Research: sources/rustfmt/tests/source/immovable_coroutines.rs

## Purpose

This is a rustfmt source fixture for closures, attributes, async/coroutine syntax.

## Important APIs and Data Structures

Visible Rust surfaces include functions: `foo`.

## Control Flow

The rustfmt test harness reads this source fixture, parses the Rust syntax where possible, applies the active configuration, emits formatted output, and compares it with the matching target fixture.

## Dependencies

The fixture depends on the rustfmt parser and pretty-printer. Most identifiers are syntactic inputs for formatting tests rather than linked dependencies.

## Integration Points

It integrates with rustfmt source/target comparison tests under `sources/rustfmt/tests/source` and contributes coverage for closures, attributes, async/coroutine syntax.

## Risks

Key risks are normalizing intentionally awkward whitespace so the fixture no longer tests the intended edge case.

## Test and Build Signals

The main signal is the rustfmt test suite producing output identical to the matching target fixture, with no parser panic and no unintended module traversal failure.
