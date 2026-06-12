# Research: sources/rust-clippy/clippy_lints/src/methods/search_is_some.rs

## Purpose
Detects search methods followed by `is_some()` or `is_none()`, suggesting `any` for iterators or `contains` for strings.

## Important APIs/Data Structures
The entry point is `pub(super) fn check`. Inputs include the search method symbol, boolean for `is_some` versus `is_none`, search receiver/argument, the option receiver, and method span.

## Control Flow
For iterator searches, it builds `any(predicate)` and rewrites closure argument dereferencing for `find`. `is_none` becomes negated `any`, parenthesized when the expression remains a method receiver. For string `find`, it suggests `contains` or negated `contains` when both receiver and argument are string-like.

## Dependencies
Uses type-based definition lookup, closure pattern inspection, `deref_closure_args`, snippet helpers, receiver-of-method detection, and symbols.

## Integration Points
Emits `SEARCH_IS_SOME`. It is called after the methods pass identifies a search call feeding an option check.

## Risks
`find` closure semantics differ because `find` receives references while `any` receives items, so closure rewrite accuracy is central.

## Test/Build Signals
Tests should cover iterator `find().is_some`, `position`, `is_none`, string `find`, closure reference patterns, chained receiver contexts, and applicability downgrades.
