# Research: sources/rust/compiler/rustc_passes/src/reachable.rs

## Purpose
This file computes the local definitions that are reachable for downstream codegen or runtime MIR use. It is not general source-level liveness; it answers which symbols or MIR bodies must remain available across crate boundaries.

## Important APIs/data structures
`recursively_reachable` identifies generic, cross-crate-inlinable, or const functions whose bodies must be scanned. `ReachableContext` stores `TyCtxt`, optional typeck results, the `reachable_symbols` set, a worklist, and whether any output is a library. `check_item`, `has_custom_linkage`, and `reachable_set` seed and run the analysis.

## Control flow
`reachable_set` determines whether the crate emits a library-like artifact, then seeds the worklist from effective visibility at `ReachableThroughImplTrait`, local lang items, custom-linkage items, and non-exported trait impl items that may be needed by generic inlinable code. `ReachableContext::propagate` scans worklist items once. `propagate_node` marks symbols differently for binaries versus libraries and recursively visits function bodies, trait defaults, impl items, closures, const initializers, and statics when their code or evaluated allocations can expose references. `visit_expr`, `visit_inline_asm`, `DefIdVisitor`, and `propagate_from_alloc` discover referenced definitions from HIR, inline asm operands, types, vtables, statics, functions, and allocations.

## Dependencies
The file depends on HIR visitors, `TypeckResults`, effective visibility from `rustc_privacy`, codegen attributes, const/static evaluation, MIR allocation provenance, type visitors, crate types, and lang item queries.

## Integration points
`provide` installs `reachable_set`. Metadata encoding and codegen use this set to decide what must be exported or encoded for downstream crates. It also coordinates with custom linkage, lang items, EII symbol aliases, and privacy results.

## Risks
The analysis is conservative for generic code: all trait impl items may become reachable because exact method dispatch can be unknown. Const evaluation paths must distinguish references in final allocation values from references only used during evaluation. Binary outputs suppress most reachability except extern/custom-linkage cases. Missing a reachable item can cause downstream link or metadata failures.

## Test/build signals
Relevant tests cover public APIs, cross-crate inlining, const fn returning function/static pointers, statics with provenance, inline asm `sym`, trait defaults, custom linkage, EII aliases, and binary versus library crate types. Build signals include successful metadata/codegen for downstream crates using exported APIs.
