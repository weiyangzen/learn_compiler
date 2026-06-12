# Research: sources/rust/compiler/rustc_mir_dataflow/src/framework/visitor.rs

## Purpose

`visitor.rs` provides sequential inspection of dataflow results across many MIR locations. It is the batch-oriented counterpart to `ResultsCursor`.

## Important APIs and Data Structures

- `visit_results` visits caller-specified basic blocks.
- `visit_reachable_results` visits reachable blocks in traversal order.
- `ResultsVisitor<'tcx, A>` defines callbacks for block start/end and after each early or primary statement/terminator effect.

## Control Flow

`visit_results` clones each block entry state into a reusable state value, then delegates direction-specific traversal to `A::Direction::visit_results_in_block`. Debug builds assert each requested block is reachable. `visit_reachable_results` obtains reachable blocks from MIR traversal and calls `visit_results`.

## Dependencies

The file depends on MIR `Body`, `BasicBlock`, `Location`, traversal utilities, and framework `Analysis`, `Direction`, and `Results`.

## Integration Points

Graphviz `StateDiffCollector` implements `ResultsVisitor`. Other analyses or diagnostics can implement the trait when they need to inspect all dataflow points more efficiently than many random cursor seeks.

## Risks

Like cursors, visitors expose states after effects rather than before all effects, so callback names must be read carefully. The primary terminator callback intentionally excludes call-return edge effects.

## Test and Build Signals

Signals include correct Graphviz diffs, successful traversal of reachable blocks, and no debug assertion failures when callers choose block sets. Direction-specific visitor behavior is indirectly covered by framework tests and dump output.
