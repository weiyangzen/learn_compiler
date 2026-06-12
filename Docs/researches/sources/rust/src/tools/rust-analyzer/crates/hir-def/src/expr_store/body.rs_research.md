# Research: sources/rust/src/tools/rust-analyzer/crates/hir-def/src/expr_store/body.rs

## Purpose

This file defines `Body`, the lowered representation for definitions with executable or const-evaluable bodies, and `BodySourceMap`, its syntax mapping. It is the query boundary that turns function, const, static, and enum-variant const-arg syntax into an `ExpressionStore`.

## Important APIs/Data Structures

- `Body` contains an `ExpressionStore`, function parameter pattern IDs, and up to two self bindings.
- `self_params` stores the real `self` binding first and, for async/gen-style functions, a second coroutine self binding.
- `BodySourceMap` contains optional self-parameter syntax plus an `ExpressionStoreSourceMap`.
- `Body::with_source_map` is a tracked LRU query returning `Arc<Body>` and `BodySourceMap`.
- `Body::of` returns only the shared `Arc<Body>`.
- Convenience APIs include `root_expr`, `self_param`, `coroutine_self_binding`, `pretty_print`, `pretty_print_expr`, and `pretty_print_pat`.
- `BodySourceMap::self_param_syntax` returns the source pointer for `self`.

## Control Flow

`Body::with_source_map` pattern matches `DefWithBodyId`. For functions it looks up the source, records the parameter list, detects `async` and `gen` tokens, and extracts the function body expression. For consts and statics it extracts their body expression. For variants it extracts the const argument expression. It then gets the owning module and calls `lower_body` with the db, definition id, file id, module id, optional parameter list, optional body expression, and async/gen flags.

`Body::of` delegates to `with_source_map` and clones the `Arc`. `root_expr` assumes root expressions are ordered so the actual body root is last. Pretty-print helpers delegate to `expr_store::pretty`.

## Dependencies

The file depends on `ExpressionStore`, `ExpressionStoreSourceMap`, `lower_body`, pretty printers, `DefWithBodyId`, `HasModule`, `HasSource`, `Lookup`, `syntax::ast`, `span::Edition`, `arrayvec::ArrayVec`, and `triomphe::Arc`.

## Integration Points

- `ExpressionStore::of` and `ExpressionStore::with_source_map` route `ExpressionStoreOwnerId::Body` to these queries.
- Type inference and diagnostics consume `Body::of` for executable bodies.
- IDE features use `BodySourceMap` and `ExpressionStoreSourceMap` to map between syntax positions and lowered expression/pattern IDs.
- Pretty-printer methods expose debug rendering for HIR bodies, expressions, and patterns.

## Risks

- `root_expr` unwraps the last expression root; callers assume lowered bodies always contain at least one root.
- Async/gen self binding semantics rely on `lower_body` populating `self_params` in the documented order.
- Variant body extraction uses `const_arg()?.expr()`, so variants without const args produce a lowered missing/empty body path depending on `lower_body`.
- The query is LRU-limited to 512 entries; workloads with many bodies may evict and recompute.

## Test/Build Signals

There are no local tests. Behavior is covered indirectly through body lowering, expression-store, type inference, diagnostics, and pretty-print tests. The tracing span `body_with_source_map_query` helps profiling query execution.
