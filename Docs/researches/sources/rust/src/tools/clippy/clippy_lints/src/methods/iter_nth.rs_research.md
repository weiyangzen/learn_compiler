# Research: sources/rust/src/tools/clippy/clippy_lints/src/methods/iter_nth.rs

## Purpose
Implements the lint for `.iter().nth(n)` or `.iter_mut().nth(n)` on random-access collections where `.get(n)` or `.get_mut(n)` is more direct.

## Important APIs/Data Structures
The entry point is `check(cx, expr, iter_recv, iter_method, iter_span, nth_span) -> bool`. It classifies receiver types as `Vec`, `VecDeque`, or slice and uses the iterator method symbol to choose `get` versus `get_mut`.

## Control Flow
The function determines the receiver type after peeling references. If it is not one of the supported collection types, it returns `false`. Otherwise it emits `ITER_NTH` over the full expression and suggests replacing the `.iter()`/`.iter_mut()` through `.nth()` span with `get` or `get_mut`, then returns `true`.

## Dependencies
Uses `clippy_utils::res::MaybeDef`, rustc HIR expressions, diagnostic type names, spans, and `span_lint_and_then` diagnostics.

## Integration Points
The method dispatcher calls this when it recognizes an `.nth()` call whose receiver is an iterator-producing method. The boolean return lets the caller know the lint fired.

## Risks
The replacement is concise but relies on the dispatcher passing accurate spans for the iterator method and nth method. Incorrect span construction would produce malformed suggestions.

## Test/Build Signals
Tests should cover `Vec`, `VecDeque`, slices, mutable iteration, non-random-access iterators, and exact suggestion spans.
