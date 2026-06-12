# Research: sources/rust-clippy/clippy_lints/src/methods/some_filter.rs

## Purpose
Detects constructing `Some(x)` and immediately filtering it, suggesting a clearer conditional construction pattern.

## Important APIs/Data Structures
The entry point is `pub(super) fn check`, receiving the full expression, receiver, filter argument, and context needed for snippets.

## Control Flow
The check verifies that the receiver is an `Option::Some` construction and the method is `filter`. It then emits a lint with suggestions that avoid constructing an option before testing.

## Dependencies
Uses constructor resolution, HIR closures/expressions, snippets, and diagnostic builders.

## Integration Points
Emits `SOME_FILTER` from the parent methods lint module.

## Risks
Suggestions can be less direct when the predicate borrows or moves the value. Applicability should reflect whether snippets and ownership are straightforward.

## Test/Build Signals
Tests should cover simple `Some(x).filter`, closures borrowing the value, non-`Some` options, and macro-origin code.
