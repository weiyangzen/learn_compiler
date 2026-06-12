# Research: sources/rust/compiler/rustc_mir_transform/src/coverage/counters.rs

## Purpose
This module prepares and transcribes coverage counter information for basic coverage blocks. It turns graph-flow relationships into physical counters and counter expressions that later coverage lowering can embed into MIR/codegen data.

## Important APIs/data structures
`BcbCountersData` contains `NodeFlowData<BasicCoverageBlock>` and a priority list. `prepare_bcb_counters_data` builds the analysis products. `CoverageCounters` stores physical counter assignments, next counter id, per-BCB `CovTerm`s, expression table entries, and an expression memo. It uses `BalancedFlowGraph`, `NodeCounters`, `CounterTerm`, `CovTerm`, `Expression`, `CounterId`, and coverage graph BCBs.

## Control flow
Preparation wraps the `CoverageGraph` in a balanced-flow view, computes node-flow data, and builds a priority list. The priority list keeps the synthetic sink first, then sorts real nodes to prefer physical counters for return/yield or dominator-significant nodes and expressions for reloop nodes. `transcribe_counters` converts node-flow counter terms into coverage terms, treating BCBs removed by later MIR opts as zero, sorting positive and negative terms for stability/sharing, creating physical counters as needed, and building summed/subtracted expressions.

## Dependencies
It depends on the coverage graph module, balanced-flow and node-flow submodules, rustc coverage MIR data structures, `FxIndexMap`, `FxHashMap`, `DenseBitSet`, `Either`, and iterator utilities.

## Integration points
This module bridges abstract counter allocation and final coverage mappings. It is used after coverage graph construction and before insertion/transcription of concrete coverage counters for codegen. It accounts for MIR optimizations that may remove BCBs by consulting `bcbs_seen`.

## Risks
The priority list affects which nodes get physical counters versus expressions, so changes can alter instrumentation overhead and expression complexity. Removed BCBs must be treated as zero or expressions can refer to nonexistent code. Expression memoization relies on structural equality to avoid duplicate expression table entries.

## Test/build signals
Coverage tests should check loops, reloop nodes, returns/yields, optimized-away BCBs, expression sharing, stable counter/expression numbering, and correct zeroing for unseen blocks. Graph dumps and coverage map diffs are useful when changing priority ordering.
