# Research: sources/rust/src/tools/clippy/clippy_lints/src/methods/map_all_any_identity.rs

## Purpose
Detects `.map(f).all(identity)` and `.map(f).any(identity)` and suggests moving the mapping function directly into `all` or `any`.

## Important APIs/Data Structures
The entry point is `check(cx, expr, recv, map_call_span, map_arg, any_call_span, any_arg, method)`. It relies on `is_expr_identity_function` for the `all`/`any` predicate.

## Control Flow
The function confirms both the final method and preceding `map` receiver resolve to `Iterator`, confirms the `any`/`all` argument is identity, constructs the combined map-through-final-call span, obtains the source of the map argument, and suggests replacing the chain with `all(map_arg)` or `any(map_arg)`.

## Dependencies
Uses Clippy diagnostics, identity-function detection, source-text retrieval, HIR expressions, spans, and type-based method resolution.

## Integration Points
Called by method-chain analysis when a boolean-consuming iterator method follows `map`. Emits `MAP_ALL_ANY_IDENTITY`.

## Risks
The replacement depends on extracting exact source for the map argument. If source text is unavailable, no diagnostic is emitted.

## Test/Build Signals
Tests should include `all`, `any`, closure and function-path map arguments, non-identity predicates, non-iterator methods, and exact verbose suggestion spans.
