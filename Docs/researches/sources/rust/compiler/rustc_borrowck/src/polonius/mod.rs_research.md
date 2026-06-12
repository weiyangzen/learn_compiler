# Research: sources/rust/compiler/rustc_borrowck/src/polonius/mod.rs

## Purpose
This file is the module root and conceptual hub for the in-tree `-Zpolonius=next` implementation. It defines `PoloniusContext`, live-loan storage, constraint direction semantics, and the method that computes live loans by traversing localized region/CFG constraints.

## Important APIs/Data Structures
- `LiveLoans = SparseBitMatrix<PointIndex, BorrowIndex>` records which loans are live at CFG points.
- `PoloniusContext` stores an optional localized graph, live-region variance directions, and `boring_nll_locals` used for diagnostics parity.
- `ConstraintDirection` classifies variance-derived liveness edge direction.
- `PoloniusContext::compute_loan_liveness` builds/traverses the localized graph and records live loans in `RegionInferenceContext`.
- `LoanLivenessVisitor` records loans when traversal reaches a point where the region is live.

## Control Flow
During NLL computation, if `PoloniusContext` exists and there are loans, `compute_loan_liveness` obtains liveness from `RegionInferenceContext`, builds `LocalizedConstraintGraph` from outlives constraints, traverses it from each borrow reserve point, records live loan bits, stores them in `regioncx`, and retains the graph for later dumping.

The visitor only records a loan at a point if the traversed region is live at that point. Its comments describe known approximation issues around kills, backward traversal, and flow-insensitive kill/use maps.

## Dependencies
The file wires together `constraints`, `dump`, `legacy`, and `liveness_constraints`. It depends on `BorrowSet`, `RegionInferenceContext`, `LivenessValues`, `SparseBitMatrix`, `PointIndex`, `BorrowIndex`, MIR `Body`, and region vids.

## Integration Points
`nll.rs::compute_regions` calls `compute_loan_liveness` before region solving. `dataflow::Borrows` can then use recorded live loans when computing loans in scope. `dump_polonius_mir` reads the stored graph and variance data for debug output. Diagnostics use `boring_nll_locals` to align Polonius next with NLL diagnostics.

## Risks
The comments explicitly flag approximation risk: naive reachability with backward edges and kills may not fully model the intended two-transitive-closure semantics. Missing variance data falls back elsewhere to bidirectional flow. Because this is experimental, correctness and diagnostics parity with NLL are active concerns.

## Test/Build Signals
The strongest signals are Polonius-next UI tests, crater-style comparisons against NLL, diagnostics parity tests, and dump tests. Performance should be watched on bodies with many loans because traversal is per loan.
