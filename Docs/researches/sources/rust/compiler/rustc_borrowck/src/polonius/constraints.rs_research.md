# Research: sources/rust/compiler/rustc_borrowck/src/polonius/constraints.rs

## Purpose
This file defines and traverses the localized constraint graph used by `-Zpolonius=next`. It converts NLL outlives constraints into a reachability graph over `(region, CFG point)` nodes, combining typeck subset edges, liveness edges, universal-region propagation, and variance-directed forward/backward flow.

## Important APIs/Data Structures
- `LocalizedNode { region, point }` identifies a region at a specific `PointIndex`.
- `LocalizedConstraintGraph` stores physical localized edges and logical all-points region edges.
- `LocalizedConstraintGraphVisitor` receives traversal callbacks for visited nodes and discovered successors.
- `LocalizedConstraintGraph::new` indexes `OutlivesConstraint` values as physical `Locations::Single` edges or all-point logical edges.
- `LocalizedConstraintGraph::traverse` performs per-loan DFS from each loan’s reserve point.
- `compute_forward_successor` and `compute_backward_successor` encode variance-sensitive liveness edges.

## Control Flow
Graph construction separates single-location constraints from all-location constraints. Traversal resets `visited` and `stack` for each loan, starts at `(loan.region, reserve_point)`, and discovers successors from four sources: physical typeck edges at the current point, forward CFG liveness edges, backward CFG liveness edges for non-universal regions, and logical all-points edges. Forward and backward edges are only produced if liveness and variance permit them; missing variance falls back to bidirectional reachability.

## Dependencies
The module depends on `BorrowSet`, NLL `OutlivesConstraint`, `LivenessValues`, `UniversalRegions`, MIR CFG successors/predecessors, `SparseIntervalMatrix` liveness data, `BorrowIndex`, and `ConstraintDirection` from `polonius::mod`.

## Integration Points
`PoloniusContext::compute_loan_liveness` builds this graph and records live loans through a visitor. `polonius/dump.rs` traverses the same graph with a collector to render localized constraints. It is downstream of NLL/typeck constraints and upstream of borrow dataflow that consumes recorded live loans.

## Risks
Traversal semantics are still experimental. Missing variance creates conservative bidirectional edges that may over-propagate loans. Backward “time-travel” edges interact subtly with loan kills, as documented in `polonius/mod.rs`. The graph is lazy, so visitor side effects depend on traversal order and `visited` granularity.

## Test/Build Signals
`-Zpolonius=next` borrowck tests, NLL comparison tests, and Polonius MIR dump tests are the main signals. Performance regressions may show up on large CFGs or many loans because traversal is per loan, even though edges are lazily materialized.
