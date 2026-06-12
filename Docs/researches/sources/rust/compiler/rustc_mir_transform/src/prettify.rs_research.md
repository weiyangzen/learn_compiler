# Research: sources/rust/compiler/rustc_mir_transform/src/prettify.rs

## Purpose
`prettify.rs` contains two disabled-by-default MIR passes that reorder MIR for human readability: basic blocks into reverse postorder and locals into first-use order.

## Important APIs/Data Structures
The pass types are `ReorderBasicBlocks` and `ReorderLocals`. Helper visitors are `BasicBlockUpdater`, `LocalFinder`, and `LocalUpdater`. `permute` applies an index permutation to an `IndexVec`.

## Control Flow
`ReorderBasicBlocks` computes reverse postorder, exits if already sorted, remaps all terminator successors through `BasicBlockUpdater`, then permutes the basic block vector. `ReorderLocals` first tracks return place and arguments, visits blocks to record first actual uses, tracks any never-seen locals, rewrites all local references through `LocalUpdater`, then permutes `local_decls`.

## Dependencies
The file depends on MIR visitors, `DenseBitSet`, `IndexVec`, `IndexSlice`, `TyCtxt`, and session enablement.

## Integration Points
Both passes are off at all normal levels and are enabled manually with `-Zmir-enable-passes=+ReorderBasicBlocks,+ReorderLocals`. They are diagnostic/readability tools rather than compiler-value optimizations.

## Risks
Reordering blocks or locals can make MIR dumps easier to read but changes numbering that tests or debugging workflows may implicitly rely on. Arguments and return place must not be reordered.

## Test/Build Signals
Signals are MIR dump diffs under explicit pass enablement, successful validation after remapping successors/locals, and stability of argument/return-place indices.
