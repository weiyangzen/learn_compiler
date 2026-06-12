# Research: sources/rust-clippy/clippy_lints/src/methods/unnecessary_join.rs

## Purpose
Detects joining a collection of strings with an empty separator where concatenation or direct collection is clearer.

## Important APIs/Data Structures
The entry point is `pub(super) fn check`, receiving the call expression, receiver, separator argument, and method span context.

## Control Flow
The check verifies the separator is empty and the receiver is a suitable string slice/vector-like collection. It then suggests a simpler replacement, typically `concat`.

## Dependencies
Uses string literal inspection, type information, snippets, and `span_lint_and_sugg`.

## Integration Points
Emits `UNNECESSARY_JOIN` for candidate `join` calls.

## Risks
Replacement depends on receiver type and available methods. Non-empty separators must not lint because they change output.

## Test/Build Signals
Tests should include empty and non-empty separators, arrays/slices/vectors of strings, non-string collections, and suggestion applicability.
