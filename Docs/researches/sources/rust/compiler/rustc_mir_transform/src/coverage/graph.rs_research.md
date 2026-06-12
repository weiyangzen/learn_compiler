# Research: sources/rust/compiler/rustc_mir_transform/src/coverage/graph.rs

## Purpose

`graph.rs` builds a coverage-specific control-flow graph over `BasicCoverageBlock`s. It compresses chains of MIR `BasicBlock`s whose control-flow distinctions do not matter for coverage, filters out unwind and false-edge successors, and precomputes graph relationships needed by coverage counters and span mapping.

## Important APIs and Data Structures

- `CoverageGraph` stores BCB data, MIR-BB-to-BCB mapping, successor/predecessor lists, dominators, dominator-order ranks, loop-header bits, and enclosing-loop-header links.
- `CoverageGraph::from_mir()` is the constructor used by instrumentation.
- `BasicCoverageBlockData` stores the MIR basic blocks in a BCB and `is_out_summable`.
- `bcb_from_bb()`, `iter_enumerated()`, `dominates()`, `cmp_in_dominator_order()`, and `reloop_predecessors()` expose graph queries.
- `CoverageSuccessors` wraps coverage-relevant successor targets and records whether the terminator is a `Yield`.
- `CoverageRelevantSubgraph` adapts MIR basic blocks to graph traversal with filtered successors.

## Control Flow

Construction first calls `compute_basic_coverage_blocks()`, which depth-first traverses reachable MIR from `START_BLOCK`, skips `Unreachable` blocks, and accumulates maximal chains. A new BCB is flushed when the previous terminator is not out-chainable or the current block does not have the previous block as its only predecessor. After BCB creation, the graph maps each BCB's last MIR terminator through `bcb_filtered_successors()`, deduplicates successor BCBs, derives predecessors, computes dominators, assigns reverse-postorder dominator ranks, marks loop headers, and records nearest enclosing loop headers.

## Dependencies

The file uses `rustc_data_structures::graph` traversal and dominator utilities, `DenseBitSet`, `FxHashSet`, `IndexVec`, MIR `BasicBlock` and `TerminatorKind`, and coverage newtypes from `rustc_middle::mir::coverage`.

## Integration Points

`InstrumentCoverage` builds this graph before extracting mappings and preparing counters. `from_mir.rs` uses BCB membership to attach spans to coverage nodes. `mappings.rs` resolves branch marker basic blocks back to BCBs. The counters module uses successors, predecessors, `is_out_summable`, dominator ordering, and loop/reloop information to assign counter expressions.

## Risks

The filtered successor rules define the semantic shape of coverage; treating `Call`, `FalseUnwind`, `Drop`, or `Yield` incorrectly changes counts. Deduplication preserves first successor order, so any downstream ordering assumption depends on this behavior. The chainability rule uses MIR predecessor lists, not filtered predecessors, which should remain aligned with the intended simplification. Assertions require all BCB nodes to be reachable and `START_BCB` to begin at `START_BLOCK`.

## Test and Build Signals

The local `coverage/tests.rs` graph tests cover straight-line compression, branching, loops, nested loops, and predecessor/successor shape. Broader coverage tests should exercise unwinds, `Yield`, calls without targets, inline asm targets, and duplicate `SwitchInt` targets. Dominator assertions and the `START_BCB` assertions are direct build/test signals for graph construction regressions.
