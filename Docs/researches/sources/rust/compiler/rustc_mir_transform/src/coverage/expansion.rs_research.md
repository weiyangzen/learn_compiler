# Research: sources/rust/compiler/rustc_mir_transform/src/coverage/expansion.rs

## Purpose
This module builds an expansion tree for coverage mapping. It groups MIR-derived spans by macro/expansion context, links expansion call sites to parents, and computes BCB ranges needed to represent expansions in coverage mappings.

## Important APIs/data structures
`SpanWithBcb` pairs a `Span` with a `BasicCoverageBlock`. `ExpnTree` wraps an indexed map from `ExpnId` to `ExpnNode`. `ExpnNode` stores expansion metadata, call-site parentage, function signature/body spans, ordinary spans, child expansions, min/max BCBs, branch spans, and hole spans. `MinMaxBcbs` records dominator-order bounds.

## Control flow
`build_expn_tree` extracts raw MIR spans with BCBs, creates a node for each span's outer expansion, and walks call-site expansion parents to create ancestors and child links. It sorts nodes into depth-first order from the root and verifies every node was visited. It then computes min/max BCBs bottom-up using immediate spans and child ranges. Finally it associates HIR function signature/body spans, hole spans, and MIR-recorded branch spans with their expansion nodes, returning an `ExpnTree`.

## Dependencies
The module depends on coverage span extraction from MIR, `CoverageGraph` dominator ordering, `ExtractedHirInfo`, `MappingsError`, rustc span expansion data (`ExpnId`, `ExpnKind`, `Span`), and indexed map/set data structures.

## Integration points
Coverage mapping generation uses this tree to refine spans across macro expansions, carve out holes, handle branch spans, and produce mappings for child expansions based on BCB dominance ranges. It bridges MIR-level coverage extraction and HIR/source expansion context.

## Risks
Depth-first sorting assumes all relevant expansion ancestors are reachable from `ExpnId::root`; otherwise `TreeSortFailure` is returned. Min/max BCB computation relies on graph dominator order being meaningful for all referenced BCBs. Dummy call-site spans are filtered out, so malformed or missing expansion data can limit tree connectivity.

## Test/build signals
Coverage tests should cover plain functions, macro-expanded code, nested expansions, function signature/body spans in expansions, branch spans, hole spans, and mappings where MIR optimizations alter BCB dominance ranges. Failures may surface as `MappingsError::TreeSortFailure` or incorrect coverage regions.
