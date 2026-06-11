# Research: sources/llvm-project/llvm/lib/Transforms/Instrumentation/BlockCoverageInference.cpp

Source group: `group-006664-98b0fdf49222`
Grouped report: `Docs/researches/groups/group-006664-98b0fdf49222_research.md`

## `sources/llvm-project/llvm/lib/Transforms/Instrumentation/BlockCoverageInference.cpp`
Purpose: computes a minimal set of basic blocks that must be instrumented so block execution coverage for the rest can be inferred from CFG dependencies.

Important symbols/configuration:
- Main state lives in `PredecessorDependencies` and `SuccessorDependencies`; a block is instrumented iff both dependency sets are empty in `shouldInstrumentBlock()`.
- Constructor immediately runs `findDependencies()`, enforces `ForceInstrumentEntry` if requested, and updates statistics.
- `getInstrumentedBlocksHash()` CRC-hashes the indices of instrumented blocks for stable identification.
- Debug/visualization support includes `dump()`, `viewBlockCoverageGraph()`, and DOT graph traits that color instrumented nodes gray and dependency edges red/blue.

Dependencies/integration role:
- Uses DFS helpers and `BasicBlockUtils`, plus graph visualization support from `GraphWriter`.
- Eligibility gate is conservative: skips `noreturn` functions and functions with more than 1500 blocks, and aborts if some block cannot reach a terminal block.
- Algorithm computes, for each block, forward reachability from entry and reverse reachability from terminals while avoiding the block, then derives predecessor/successor inference dependencies.
- Afterwards it builds a mutual-dependency graph, assumed to decompose into paths, and clears one side of dependencies along each path to break cycles and achieve a valid instrumentation set.

Risks:
- Current implementation is explicitly quadratic in number of blocks; size cutoff is a hard practical guardrail.
- Correctness relies on CFG assumptions: every block must reach a terminal, and the mutual-dependency graph is treated as path-only.
- If ineligible, the dependency maps remain empty and callers must interpret that as “instrument everything” behavior through `shouldInstrumentBlock()`.

Study notes:
- Best mental model: ambiguous blocks are those not inferable from only predecessors or only successors; the second phase trims cycles among mutually dependent blocks.
- `ForceInstrumentEntry` is implemented by clearing the entry block’s dependencies, not by a separate override path.
