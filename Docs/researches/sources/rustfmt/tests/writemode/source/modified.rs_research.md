# Research: sources/rustfmt/tests/writemode/source/modified.rs

## Purpose

This fixture tests the legacy `rustfmt-write_mode: modified` path on a small file with heavily split function and attribute syntax.

## Important APIs and Data Structures

Important elements are the `modified` write-mode directive, split `fn blah()` tokens, a split `#[cfg(a, b)]` attribute, and a normal `fn main () {}` tail.

## Control Flow

Rustfmt identifies formatting changes and emits only modified content according to the write-mode behavior under test.

## Dependencies

It depends on write-mode handling, function formatting, attribute formatting, and diff/change detection.

## Integration Points

The file integrates with rustfmt writemode regression tests for modified-output behavior.

## Risks

Risks include stale behavior because `write_mode` is legacy configuration, missed edits when tokens are split across lines, and incorrect handling of cfg attributes.

## Test and Build Signals

Signals are writemode fixture comparisons for modified output.
