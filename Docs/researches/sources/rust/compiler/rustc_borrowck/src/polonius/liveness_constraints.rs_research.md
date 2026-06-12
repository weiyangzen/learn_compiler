# Research: sources/rust/compiler/rustc_borrowck/src/polonius/liveness_constraints.rs

## Purpose
This file records variance information for regions appearing in live values so `-Zpolonius=next` can create directionally correct liveness edges in the localized constraint graph.

## Important APIs/Data Structures
- `PoloniusContext::record_live_region_variance` runs variance extraction for a type-like value.
- `VarianceExtractor` implements `TypeRelation` by relating a value with itself and tracking ambient variance.
- `ConstraintDirection::{Forward, Backward, Bidirectional}` is recorded per `RegionVid`.
- `UniversalRegions::to_region_vid` maps encountered regions into vids.

## Control Flow
The public method initializes `VarianceExtractor` with covariant ambient variance and relates the value to itself. As relation descends through type arguments, `relate_args_with_variances` updates ambient variance. When a region is encountered, bound and erased regions are ignored, bivariant cases emit no edge, and covariant/contravariant/invariant cases map to forward/backward/bidirectional directions. Multiple observations of the same region combine to bidirectional if they disagree.

## Dependencies
The module depends on rustc type relation machinery, `TyCtxt`, `TypeVisitable`, `Relate`, generic argument variances from `tcx.variances_of`, and `UniversalRegions`.

## Integration Points
MIR type checking records live-region variance into `PoloniusContext`. `polonius/constraints.rs` later consults `live_region_variances` when building forward and backward liveness successors. Missing entries fall back to bidirectional in the graph traversal code.

## Risks
The extractor deliberately ignores bound and erased regions, with FIXMEs noting unresolved upstream or tainted-by-errors cases. Missing variance is treated conservatively, which may over-propagate loans and reduce precision. The implementation uses `TypeRelation` in an unusual self-relation mode and asserts both sides are equal.

## Test/Build Signals
`-Zpolonius=next` tests involving higher-ranked types, contravariant function arguments, invariant containers, promoted/const-generic cases, and diagnostics parity with NLL are important signals. Type-system API changes to `TypeRelation` or variance handling will surface as build failures.
