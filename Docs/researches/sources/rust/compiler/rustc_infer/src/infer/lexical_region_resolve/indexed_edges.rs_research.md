# Research: sources/rust/compiler/rustc_infer/src/infer/lexical_region_resolve/indexed_edges.rs

## Purpose

This helper builds adjacency indexes over region constraints for lexical region resolution diagnostics. It is used on error paths to walk constraints connected to a region variable without repeatedly scanning the whole constraint list.

## Important APIs/data structures

- `EdgeDirection` selects outgoing or incoming adjacency.
- `ConstraintPair<'data, 'tcx>` aliases a constraint plus borrowed origin.
- `IndexedConstraintEdges<'data, 'tcx>` stores `out_edges` and `in_edges` as `IndexVec<RegionVid, Vec<...>>`.
- `build_index` creates both adjacency maps from `RegionConstraintData`.
- `adjacent_edges` returns the selected edge slice for a variable.

## Control flow

`build_index` first iterates all decomposed outlives constraints and pushes out-edges for `VarSubVar` and `VarSubReg`, keyed by the sub variable. It then performs a reverse iteration to build in-edges for `VarSubVar` and `RegSubVar`, keyed by the super variable; the reverse order preserves existing test expectations. Equality constraints are unreachable because lexical resolution expects constraints to have been decomposed into outlives constraints.

## Dependencies

The file depends on `RegionConstraintData`, `Constraint`, and `ConstraintKind` from region constraints; `SubregionOrigin` for diagnostics; `RegionVid` and `IndexVec` for dense variable indexing.

## Integration points

`lexical_region_resolve::mod` constructs this index lazily only when an `ErrorValue` variable must be diagnosed. The adjacency data drives graph walks that find lower and upper concrete bounds for `SubSupConflict` and universe conflict reporting.

## Risks

This code assumes `num_vars` matches all region variables appearing in constraints. If constraint decomposition changes and equality constraints reach this layer, the `unreachable!` paths will panic. The reverse-order in-edge behavior is test-sensitive; changing it may perturb diagnostics even if solving remains semantically equivalent.

## Test/build signals

There are no local tests. Signals come from region diagnostic UI tests where error ordering, influencing spans, and conflict explanations depend on the adjacency walk order.
