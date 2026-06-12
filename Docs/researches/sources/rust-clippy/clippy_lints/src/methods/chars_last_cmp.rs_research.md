# Research: sources/rust-clippy/clippy_lints/src/methods/chars_last_cmp.rs

## Purpose
Implements the `CHARS_LAST_CMP` check for comparisons of a string's last character against `Some(c)`, suggesting `ends_with(c)`.

## Important APIs/Data Structures
The only entry point is `check`, which delegates to `chars_cmp::check`. It supplies method chains `[chars, last]` and `[chars, next_back]`, the lint object, and the `ends_with` suggestion.

## Control Flow
The function first attempts to match `.chars().last()`. If that does not lint, it attempts `.chars().next_back()`. A successful delegated check emits the diagnostic and returns true.

## Dependencies
Depends on `crate::methods::chars_cmp`, `clippy_utils::sym`, rustc `LateContext`, and the parent lint constant `CHARS_LAST_CMP`.

## Integration Points
Called by the methods dispatcher for binary comparison expressions involving character-iterator chains.

## Risks
All semantic risk is inherited from `chars_cmp.rs`; this wrapper mainly risks missing alternate chain forms if not listed.

## Test/Build Signals
Tests should cover `.last()`, `.next_back()`, equality, inequality, non-string receivers, and cases handled by the unwrap-specific wrapper instead.
