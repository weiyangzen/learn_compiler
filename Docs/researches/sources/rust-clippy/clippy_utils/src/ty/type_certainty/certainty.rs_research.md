# Research: sources/rust-clippy/clippy_utils/src/ty/type_certainty/certainty.rs

## Purpose
This file defines the lattice-like certainty values used by `type_certainty` to combine evidence about whether an expression's type is known without outside inference context.

## Important APIs/data structures
`Certainty` has three states: `Uncertain`, `Certain(Option<DefId>)`, and `Contradiction`. `Meet` and `TryJoin` are small combining traits. Public helper functions `meet` and `join` fold iterators of `Certainty` values.

## Control flow
`Meet` behaves like an "all evidence must be certain" operation, with `Uncertain` dominating and `DefId`s intersecting. `join` behaves like an "any evidence can prove certainty" operation, preserving compatible `DefId`s and producing `Contradiction` for incompatible concrete IDs. `join_clearing_def_ids` deliberately drops IDs before joining aggregate evidence. Utility methods clear, attach, extract, and test `DefId` payloads.

## Dependencies
The only rustc dependency is `rustc_hir::def_id::DefId`; otherwise the file uses standard traits.

## Integration points
`mod.rs` in the same `type_certainty` directory uses these operations while walking expressions, paths, generic arguments, and local bindings. The optional `DefId` is used to repair unresolved type-relative path segments.

## Risks
The semantics are heuristic-specific and should not be treated as a general type lattice. A `Contradiction` indicates an internal bug in the heuristic, not ordinary Rust ambiguity. Callers must choose `join` versus `join_clearing_def_ids` carefully or they may accidentally propagate a value definition as a type identity.

## Test/build signals
There are no local tests. Debug assertions in `join` catch incompatible `DefId` joins during development, while downstream certainty behavior is tested through lints using `expr_type_is_certain`.
