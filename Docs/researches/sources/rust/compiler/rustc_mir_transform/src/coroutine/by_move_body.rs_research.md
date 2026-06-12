# Research: sources/rust/compiler/rustc_mir_transform/src/coroutine/by_move_body.rs

## Purpose
This helper constructs the by-move coroutine body used for `FnOnce`/`AsyncFnOnce` calls of coroutine closures. It turns a body whose inner coroutine borrowed from the parent closure into a body that owns the necessary captures after the parent closure is consumed.

## Important APIs/data structures
The exported entry point is `coroutine_by_move_body_def_id`. `MakeByMoveBody` is a `MutVisitor` that rewrites capture-struct field projections and the self local type. The analysis uses closure/coroutine capture metadata, `ty::analyze_coroutine_closure_captures`, `UnordMap<FieldIdx, ...>`, HIR `Projection` values, and a synthetic `DefKind::SyntheticCoroutineBody`.

## Control flow
The function starts from the built MIR for a coroutine closure and returns the original def id if errors or already-`FnOnce` conditions make a separate body unnecessary. It analyzes parent closure captures against child coroutine captures, computing a field remapping with parent field index, remapped type, whether to peel an existing deref, and any bridging field/deref projections. For non-`FnOnce` coroutine closures it clones the body, visits places to rewrite capture projections from child by-ref fields to parent by-move fields, removes obsolete fake borrows, changes the capture-struct local type, creates a synthetic body definition, feeds required query data, and stores the cloned MIR under that definition.

## Dependencies
It depends on rustc type and HIR capture metadata, MIR mutation APIs, query feeding through `tcx.create_def`, `Steal` for storing MIR, and `MirDumper` for dumps. It is a submodule of the main coroutine transform.

## Integration points
The generated body is resolved when `FnOnce` or `AsyncFnOnce` needs a future that owns captures. It inherits codegen attributes, coverage attributes, constness, coroutine kind, spans, generics, predicates, and parameter environment from the original coroutine body while changing its type to the by-move coroutine type.

## Risks
Projection remapping must correctly account for precise captures, parent by-ref captures, child by-ref captures, and erased lifetime reference types. Peeling a deref assumes the MIR place has the expected deref layer; if capture lowering changes, this can ICE. Duplicating query-fed metadata must stay complete enough for later inlining, coverage, and codegen queries.

## Test/build signals
Tests should cover async closures called as `AsyncFn`, `AsyncFnMut`, and `AsyncFnOnce`, moved captures, borrowed captures, precise field captures, mutable reborrows, fake borrow removal, and error-tainted bodies. MIR dumps for the synthetic body should show capture fields rewritten to owned parent fields.
