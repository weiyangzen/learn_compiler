# Research: sources/llvm-project/llvm/lib/Target/SPIRV/SPIRVMergeRegionExitTargets.cpp

Source group: `group-006583-bd22d8068d02`
Grouped report: `Docs/researches/groups/group-006583-bd22d8068d02_research.md`

## `sources/llvm-project/llvm/lib/Target/SPIRV/SPIRVMergeRegionExitTargets.cpp`
- Purpose: function pass that rewrites convergence regions with multiple external exit targets so each region exits through one synthetic block.
- Important symbols: `createExitVariable`, `createVariable`, `runOnConvergenceRegionNoRecurse`, recursive DFS wrapper `runOnConvergenceRegion`, debug validator `validateRegionExits`, and pass wrapper `SPIRVMergeRegionExitTargetsLegacy`.
- Dependencies/integration: depends on `SPIRVConvergenceRegionAnalysis`, `LoopInfo`, dominator/loop infrastructure, and LLVM IR CFG rewriting utilities; new exit block stores an integer tag in an `alloca`, then dispatches through a `switch`.
- Behavior notes: exit targets and exit blocks are stabilized by function order for deterministic codegen; each exit block stores a constant/selected tag before branching; external successors are rewired to the new block; the new block is inserted into ancestor region block sets.
- Risks/study notes: comment says the algorithm is intentionally inefficient and recomputes via repeated top-down retries; only `return`, unconditional branch, and conditional branch terminators are handled, with `switch` explicitly TODO; inserted `alloca`/store/load can perturb optimization and SSA quality.
