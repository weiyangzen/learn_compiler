# Research: sources/rust-clippy/clippy_lints/src/methods/chars_last_cmp_with_unwrap.rs

## Purpose
Implements unwrap-specific `CHARS_LAST_CMP` checks, replacing last-character unwrap comparisons with `ends_with`.

## Important APIs/Data Structures
The only entry point is `check`, delegating to `chars_cmp_with_unwrap::check`. It passes the relevant last-character method chains and `ends_with`.

## Control Flow
The wrapper attempts the `.chars().last().unwrap()` chain first and then the `.chars().next_back().unwrap()` equivalent through the shared helper. The helper emits the diagnostic when the comparison operand is a char literal.

## Dependencies
Depends on `chars_cmp_with_unwrap`, `clippy_utils::sym`, rustc `LateContext`, and the `CHARS_LAST_CMP` lint constant.

## Integration Points
Called by the methods dispatcher for binary comparisons over method chains that include `unwrap`.

## Risks
The suggested `ends_with` expression does not panic on empty strings, unlike `unwrap()`. This semantic difference is the main test/documentation concern.

## Test/Build Signals
Tests should cover `.last().unwrap()`, `.next_back().unwrap()`, equality, inequality, escaped char literals, and non-char comparisons.
