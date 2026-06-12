# Research: sources/rust-clippy/clippy_lints/src/loops/unused_enumerate_index.rs

## Purpose
This submodule implements `UNUSED_ENUMERATE_INDEX`, detecting `.enumerate()` calls where the generated index is immediately bound to `_` or an otherwise unused wildcard pattern.

## Important APIs/data structures
The primary entry point is `check(cx, iter_expr, pat, ty_spans, body)`. `check_method` adapts closure-based iterator methods to the same checker. Optional `ty_spans` let the lint remove tuple type syntax from closure parameter annotations.

## Control flow
The checker requires a tuple pattern `(idx, inner)` and an iterator expression whose type is `Enumerate`. It verifies the index pattern is a wildcard in the loop or closure body, finds the originating `.enumerate()` call, checks that the method resolves to the `enumerate_method` diagnostic item, and rejects expansion spans. It maps the method span to include the preceding dot, then emits a multipart suggestion removing `.enumerate()`, tuple pattern wrappers, and optional tuple type wrappers.

## Dependencies
The file depends on diagnostic item resolution, `expr_or_init`, wildcard pattern analysis, span source range mapping, syntax context walking, HIR closure bodies, and multipart diagnostics.

## Integration points
`loops/mod.rs` calls `check` for for loops and `check_method` for iterator methods such as `for_each`, `map`, `filter_map`, `find_map`, and `flat_map`.

## Risks
The suggestion relies on precise span mapping around `.enumerate()`, tuple pattern punctuation, and optional type annotations. It avoids macro-expanded code. Patterns that look unused but have side effects through bindings are filtered by `pat_is_wild`.

## Test/build signals
Tests should cover for loops, closures, typed closure tuple parameters, `_` and wildcard-like patterns, non-wild index use, enumerate hidden behind lets via `expr_or_init`, macro spans, and exact removal of punctuation.
