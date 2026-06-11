# Research: sources/llvm-project/llvm/lib/Target/SPIRV/SPIRVStructurizer.cpp

Source group: `group-006584-47b96e9afa49`
Grouped report: `Docs/researches/groups/group-006584-47b96e9afa49_research.md`

## `sources/llvm-project/llvm/lib/Target/SPIRV/SPIRVStructurizer.cpp`
- Purpose: structurizes LLVM IR CFG into SPIR-V-compatible structured control flow by adding/ordering merge constructs, splitting problematic edges/blocks, simplifying branches, and cleaning proxy blocks.
- Important symbols: many CFG helpers plus the `SPIRVStructurizer` pass methods `addMergeForLoops`, `addMergeForNodesWithMultiplePredecessors`, `splitBlocksWithMultipleHeaders`, `addMergeForDivergentBlocks`, `splitCriticalEdges`, `removeUselessBlocks`, `addHeaderToRemainingDivergentDAG`, `sortBlocks`, and `createOpSelectMerge`.
- Dependencies: convergence-region analysis, `LoopInfo`, dominator/postdominator trees, SPIR-V intrinsics `spv_loop_merge` and `spv_selection_merge`, CFG cloning/splitting utilities, and SPIR-V metadata helpers like loop control extraction.
- Integration role: this is the main structured-control-flow legalization pass for SPIR-V. It builds a notion of divergent constructs and rewrites CFG so exits obey SPIR-V merge/continue rules.
- Risks: this is algorithmically complex and heavily shape-dependent. Many helpers assume reducible CFG, no PHIs in some cleanup paths, or only certain terminator kinds; unsupported shapes hit assertions/`unreachable`.
- Risks: it creates synthetic blocks, allocas, and even unreachable merge blocks for infinite loops to satisfy SPIR-V validity, so source CFG readability degrades in favor of backend legality.
- Study notes: comments document the intended nine-step structurization pipeline and are essential for understanding why proxy blocks and extra headers appear.
