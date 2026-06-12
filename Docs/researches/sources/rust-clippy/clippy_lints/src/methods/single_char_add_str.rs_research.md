# Research: sources/rust-clippy/clippy_lints/src/methods/single_char_add_str.rs

## Purpose
Detects `push_str` or similar string additions with a single-character string and suggests character-based APIs.

## Important APIs/Data Structures
The entry point is `pub(super) fn check`. Helpers `is_ref_char` and `is_char` inspect argument types and references to distinguish character-compatible expressions.

## Control Flow
The check inspects method arguments for single-character string literals or references to chars. It emits suggestions such as `push('x')` when the receiver and method shape allow a direct character call.

## Dependencies
Uses source snippets, HIR literal/type inspection, diagnostic suggestions, and applicability tracking.

## Integration Points
Emits `SINGLE_CHAR_ADD_STR` for method-call candidates selected by the parent methods lint.

## Risks
Escapes, Unicode scalar values, and snippet formatting can affect whether a string literal is truly one char and whether the replacement is valid.

## Test/Build Signals
Tests should include ASCII, escaped characters, multi-byte Unicode, empty/multi-character strings, char references, and non-string receivers.
