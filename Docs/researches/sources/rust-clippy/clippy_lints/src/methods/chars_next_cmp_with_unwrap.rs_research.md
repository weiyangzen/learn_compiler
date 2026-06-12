# Research: sources/rust-clippy/clippy_lints/src/methods/chars_next_cmp_with_unwrap.rs

## Purpose
Implements unwrap-specific `CHARS_NEXT_CMP` checks, replacing first-character unwrap comparisons with `starts_with`.

## Important APIs/Data Structures
The single `check` function delegates to `chars_cmp_with_unwrap::check` with chain symbols `[chars, next, unwrap]`, the `CHARS_NEXT_CMP` lint, and `starts_with`.

## Control Flow
The wrapper only configures the shared unwrap helper. The helper matches the method chain, verifies a char literal comparison operand, preserves equality or inequality, and emits a `starts_with` suggestion.

## Dependencies
Depends on `chars_cmp_with_unwrap`, `clippy_utils::sym`, rustc `LateContext`, and `CHARS_NEXT_CMP`.

## Integration Points
Called by the methods dispatcher for binary expressions involving `.chars().next().unwrap()`.

## Risks
The replacement does not panic on empty strings, unlike `unwrap()`. Tests should make this accepted lint behavior explicit.

## Test/Build Signals
Tests should cover `.next().unwrap()`, equality, inequality, escaped char literals, non-char operands, and empty-string behavior.
