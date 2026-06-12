# Research: sources/rust/compiler/rustc_monomorphize/src/graph_checks/statics.rs

## Purpose
This file checks that static initializer dependencies are acyclic on targets that require that property. It extracts the static-only subgraph from the mono item usage graph and reports strongly connected components that form cycles.

## Important APIs and Data Structures
`StaticNodeIdx` maps static graph nodes to compact indices and implements `Idx`. `StaticSccIdx` is created with `newtype_index!` for SCC indexing. `StaticRefGraph` implements `DirectedGraph` and `Successors` over `StaticNodeIdx`.

`check_static_initializers_are_acyclic` is the main function. It accepts `TyCtxt`, mono items, and `UsageMap`.

## Control Flow
The function collects all `MonoItem::Static` definitions into an `FxIndexSet`. If there are no statics, it returns. It creates `StaticRefGraph`, computes SCCs with `Sccs::new`, groups nodes by SCC, and treats SCCs with more than one node or a single self-loop as cyclic. For each cycle, nodes are sorted by span for stable diagnostics, and `StaticInitializerCyclic` is emitted.

`StaticRefGraph::successors` looks up the `used_map` for a static mono item and yields only successors that are also statics in the collected set.

## Dependencies
The file depends on `rustc_data_structures` graph SCC support, `FxIndexSet`, unordered usage maps, `rustc_index`, `DefId`, `MonoItem`, `TyCtxt`, and diagnostics from `errors.rs`.

## Integration Points
It is invoked by `graph_checks::target_specific_checks` when target options require acyclic static initializers. It relies on `collector::UsageMap` accurately recording static-to-static edges discovered during const/static allocation collection.

## Risks
The check only sees dependencies represented in the mono item graph. Missing usage edges in collection would hide cycles. Diagnostics sort by span for stability, but `FxIndexSet` insertion follows collected mono items, so stable upstream mono ordering remains relevant. `used_map` indexing assumes every collected static has a usage-map entry.

## Test and Build Signals
Tests should include direct self-referential statics, multi-static cycles, acyclic chains, and non-static dependencies. Target-specific UI tests should assert `StaticInitializerCyclic` labels and ensure no diagnostics when the target option is disabled.
