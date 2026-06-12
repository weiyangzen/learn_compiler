# Research: sources/rust-clippy/clippy_lints/src/methods/chars_next_cmp.rs

## Purpose
Implements the `CHARS_NEXT_CMP` check for comparisons of a string's first character against `Some(c)`, suggesting `starts_with(c)`.

## Important APIs/Data Structures
The single `check` function delegates to `crate::methods::chars_cmp::check` with chain symbols `[chars, next]`, the `CHARS_NEXT_CMP` lint, and the `starts_with` suggestion.

## Control Flow
No local recognition logic is implemented here. The wrapper passes the chain definition to the shared helper, which performs method-chain matching, type validation, and diagnostic emission.

## Dependencies
Depends on `chars_cmp`, `clippy_utils::sym`, rustc `LateContext`, and `CHARS_NEXT_CMP`.

## Integration Points
Called by the methods lint dispatcher for binary expressions involving `.chars().next()` comparisons.

## Risks
Semantic and suggestion risks are inherited from `chars_cmp.rs`. This wrapper is simple but must stay synchronized with method-chain names.

## Test/Build Signals
Tests should cover first-character equality, inequality, non-string receivers, `Some` comparisons, and interactions with the unwrap-specific lint.
