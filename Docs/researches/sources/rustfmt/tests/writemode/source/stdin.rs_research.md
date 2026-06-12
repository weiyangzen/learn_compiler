# Research: sources/rustfmt/tests/writemode/source/stdin.rs

## Purpose

This fixture is a minimal input for rustfmt stdin write-mode behavior.

## Important APIs and Data Structures

The file contains one poorly spaced `fn main () {}` item and no configuration directives.

## Control Flow

Rustfmt receives the source through the stdin test path, formats the function signature/body, and emits formatted text without relying on a file rewrite.

## Dependencies

It depends on normal Rust function formatting and the stdin input/output path in the rustfmt test harness.

## Integration Points

The file integrates with writemode tests that validate rustfmt can format anonymous/stdin input consistently with file input.

## Risks

Risks include path-dependent behavior where stdin lacks filename/config context, and mismatched newline handling in emitted output.

## Test and Build Signals

Signals are stdin writemode fixture comparisons and CLI tests that pipe source into rustfmt.
