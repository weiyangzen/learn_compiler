# Research: sources/rust/src/tools/clippy/clippy_lints/src/loops/unused_enumerate_index.rs

## Purpose
This file implements `UNUSED_ENUMERATE_INDEX`, detecting `.enumerate()` calls whose index part is immediately discarded with a wildcard pattern.

## Important APIs/Data Structures
The main APIs are `check(cx, iter_expr, pat, ty_spans, body)` for for-loop/closure parameter patterns and `check_method(cx, recv, arg, closure)` for iterator adapter closures. Optional `ty_spans` allow tuple type annotations to be adjusted.

## Control Flow
The check requires a tuple pattern `(idx, inner)`, an `Enumerate` iterator type, a wildcard index pattern, and a real `.enumerate()` diagnostic method call outside macro expansion. It maps the method span to include the preceding dot, then emits a multipart suggestion deleting `.enumerate()` and the tuple pattern/type wrappers. `check_method` extracts the single closure parameter and optional tuple input type, then delegates to `check`.

## Dependencies
It depends on `expr_or_init`, `pat_is_wild`, diagnostic-item resolution, span range mapping, syntax-context walking, HIR closure/body data, and `span_lint_hir_and_then`.

## Integration Points
`loops/mod.rs` invokes this for for-loops and for iterator methods such as `for_each`, `all`, `any`, `filter_map`, `find_map`, `flat_map`, and `map`.

## Risks
The lint is span-sensitive and can fail to produce suggestions when spans cannot be mapped to root context. It intentionally skips macro expansions and non-wild patterns.

## Test/Build Signals
Tests should include for-loop patterns, closure parameters with tuple type annotations, macro expansions, wildcard variants accepted by `pat_is_wild`, and adapter methods listed in `loops/mod.rs`.
