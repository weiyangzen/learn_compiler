# Research: sources/rust/compiler/rustc_mir_dataflow/src/framework/results.rs

## Purpose

`results.rs` defines the storage container for converged dataflow results.

## Important APIs and Data Structures

- `EntryStates<D>` aliases `IndexVec<BasicBlock, D>`.
- `Results<'tcx, A>` stores the analysis instance and entry state for every basic block.
- `Results::into_results_cursor` creates an owning `ResultsCursor`.

## Control Flow

The file has minimal control flow. After the solver builds `Results`, callers can move it into a cursor. Non-entry states are intentionally not stored and are recomputed by cursors or visitors.

## Dependencies

It depends on `rustc_index::IndexVec`, MIR `BasicBlock` and `Body`, and framework `Analysis` and `ResultsCursor`.

## Integration Points

`Analysis::iterate_to_fixpoint` returns `Results`. `visit_results`, Graphviz formatting, `rustc_peek`, and storage analysis helpers use `Results` as the bridge between fixpoint computation and pointwise inspection.

## Risks

Consumers must remember that `entry_states` means direction-specific block entry: start for forward analyses and post-terminator entry for backward analyses. Misinterpreting this leads to off-by-one observations.

## Test and Build Signals

Build checks validate domain typing through `Analysis`. Runtime signals come from cursors and visitors correctly reconstructing in-block states from `entry_states`.
