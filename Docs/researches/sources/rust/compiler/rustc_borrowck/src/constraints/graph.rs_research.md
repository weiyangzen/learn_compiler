# Research: sources/rust/compiler/rustc_borrowck/src/constraints/graph.rs

## Purpose
This file builds graph views over NLL outlives constraints. It supports both normal and reverse traversal so region inference and liveness computations can efficiently iterate constraints by endpoint.

## Important APIs/Data Structures
- `ConstraintGraph<D>` stores adjacency as `first_constraints` per region and `next_constraints` per constraint.
- `Normal` and `Reverse` implement `ConstraintGraphDirection` to choose edge direction for `R1: R2`.
- `NormalConstraintGraph` and `ReverseConstraintGraph` are type aliases.
- `RegionGraph` adapts constraints to `rustc_data_structures::graph` traits for SCC computation.
- `EdgesFromGraph`, `EdgesFromStatic`, and `Successors` implement iteration.

## Control Flow
`ConstraintGraph::new` walks constraints in reverse order, prepending each constraint index to the adjacency list keyed by the direction's start region. `region_graph` combines the graph with the original constraint set and static region. `RegionGraph::outgoing_regions` special-cases normal traversal from `'static` by returning all regions, otherwise it maps outgoing constraints to endpoint regions.

## Dependencies
The file depends on `OutlivesConstraintSet` and indexes from `constraints/mod.rs`, region variables from `rustc_middle::ty`, `IndexVec`, and rustc graph traits.

## Integration Points
`OutlivesConstraintSet::graph` and `reverse_graph` construct these graph views. Region inference uses the normal graph for SCCs and error reporting; liveness optimization can use the reverse graph to find regions that outlive a given region.

## Risks
Graphs are frozen snapshots; constraints added after graph construction are not represented. Direction logic must stay consistent with the meaning of `sup` and `sub`. The `'static` special case deliberately creates edges to all regions in normal mode and would be wrong if applied in reverse mode.

## Test/Build Signals
Region inference and NLL tests exercise this indirectly. Targeted tests would verify SCCs, reverse liveness traversal, and behavior of constraints involving `'static`.
