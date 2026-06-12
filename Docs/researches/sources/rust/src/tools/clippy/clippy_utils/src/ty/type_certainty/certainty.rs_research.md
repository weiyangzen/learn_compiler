# Research: sources/rust/src/tools/clippy/clippy_utils/src/ty/type_certainty/certainty.rs

## Purpose
This file defines the small lattice used by Clippy's type-certainty heuristic. It models whether an expression/type is certainly determined without outside context, uncertain, or internally contradictory, optionally carrying a type `DefId`.

## Important APIs/Data Structures
- `Certainty` has three states: `Uncertain`, `Certain(Option<DefId>)`, and `Contradiction`.
- `Meet` combines requirements where all inputs must be certain.
- `TryJoin` combines optional `DefId`s when any side can provide certainty.
- `Certainty::join`, `join_clearing_def_ids`, `clear_def_id`, `with_def_id`, `to_def_id`, and `is_certain` manipulate certainty values.
- Free functions `meet` and `join` fold iterators with all-like and any-like semantics.

## Control Flow
`Option<DefId>::meet` keeps a `DefId` only when both sides know the same id; otherwise it drops to `None`. `Option<DefId>::try_join` preserves a known id if only one side has one, accepts matching known ids, and rejects mismatched known ids. `Certainty::meet` returns `Uncertain` if either side is uncertain, preserves compatible certain information, and propagates certain information against contradiction except when both sides are contradiction. `Certainty::join` propagates contradiction, joins certain def ids, prefers certain over uncertain, and leaves two uncertain values uncertain.

## Dependencies
The file depends only on `rustc_hir::def_id::DefId` and `std::fmt::Debug`. It is private to the `ty::type_certainty` module.

## Integration Points
`type_certainty/mod.rs` imports `Certainty`, `Meet`, `join`, and `meet` to reason about expressions, path segments, generic arguments, and local bindings. The optional `DefId` is used to repair some `QPath::TypeRelative` resolutions.

## Risks
This file encodes subtle lattice semantics. In particular, `meet` and `join` do not match plain boolean logic because they also carry optional type identity. Misusing `join` where def ids should be cleared can create false contradictions or false certainty, which is why `join_clearing_def_ids` exists.

## Test/Build Signals
There are no direct unit tests. Indirect validation comes from tests for lints that call `expr_type_is_certain`. Focused tests would be valuable for mismatched `DefId` joins, certainty folding, and def-id clearing behavior.
