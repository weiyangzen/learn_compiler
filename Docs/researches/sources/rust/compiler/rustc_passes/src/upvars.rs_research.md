# Research: sources/rust/compiler/rustc_passes/src/upvars.rs

## Purpose
This file computes which outer locals are mentioned by closure-like bodies. The result feeds closure capture analysis by identifying `Res::Local` uses that are not locally bound inside the closure body.

## Important APIs/data structures
The provider is `upvars_mentioned`. `LocalCollector` records binding `HirId`s declared inside the closure body. `CaptureCollector` records an ordered `FxIndexMap<HirId, hir::Upvar>` of outer locals and first-use spans. `hir::Upvar` stores the span for diagnostics and later capture processing.

## Control flow
The provider first rejects non-closure-like definitions, then obtains the owned HIR body. It walks the body once with `LocalCollector` to collect local bindings. It walks again with `CaptureCollector`, which treats any `Res::Local` path not in the local set as an upvar. When it encounters a nested closure expression, it queries that closure's `upvars_mentioned` and treats each nested upvar as a local use in the outer closure, ensuring transitive captures such as `|b| |c| (a, b, c)` are represented correctly. Empty capture maps return `None`; non-empty maps are arena-allocated.

## Dependencies
The file depends on HIR visitors, `Res::Local`, `TyCtxt` closure classification and body lookup, `FxHashSet`, `FxIndexMap`, and HIR arena allocation.

## Integration points
`provide` installs the `upvars_mentioned` query. Later closure capture and type-checking logic can query it for closure-like definitions without rewalking HIR bodies.

## Risks
The analysis is lexical and based on HIR local bindings, so it must stay aligned with new pattern binding forms and closure-like definitions. Transitive nested closure handling depends on recursively querying child closures and can miss captures if child bodies are unavailable. The first span wins for each upvar due to `or_insert`.

## Test/build signals
Tests should cover simple captures, shadowed locals, pattern bindings, nested closures, closures with no captures, and closure-like definitions beyond ordinary closures if supported. Build signal is successful query execution without cycles for nested closure bodies.
