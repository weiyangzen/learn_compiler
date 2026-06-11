# Research: sources/llvm-project/llvm/lib/Transforms/Vectorize/VPlanUtils.h

Source group: `group-006703-8febe1c517d3`
Grouped report: `Docs/researches/groups/group-006703-8febe1c517d3_research.md`

## `sources/llvm-project/llvm/lib/Transforms/Vectorize/VPlanUtils.h`
- **Purpose:** Declares the shared VPlan utility API and a low-level CFG manipulation helper class, `VPBlockUtils`.
- **Important symbols:**
  - `vputils` declarations mirror the `.cpp` implementations: SCEV conversion, uniformity checks, header-mask recognition, uncountable-exit matching, memory-location extraction, canonical-IV increment lookup, and reduction-result/header-mask finders.
  - Inline helper `getFlagsFromIndDesc` extracts wrap/fast-math flags from `InductionDescriptor`.
  - Search templates:
    - `findRecipe` does def-use graph search through value-defining recipes.
    - `findUserOf` variants locate matching users or typed users.
- **`VPBlockUtils` role:**
  - Provides structural CFG edits: `insertBlockAfter`, `insertBlockBefore`, `insertTwoBlocksAfter`, `connectBlocks`, `disconnectBlocks`, `reassociateBlocks`, `transferSuccessors`, `insertOnEdge`, `cloneFrom`.
  - Supplies traversal/casting adapters: `blocksOnly`, `blocksAs`.
  - Exposes plain-CFG queries: `blocksInSingleSuccessorChainBetween`, `isHeader`, `isLatch`, `getPlainCFGHeaderAndLatch`, `getPlainCFGMiddleBlock`.
- **Dependencies/integration:** Sits directly on top of `VPlan.h` and `VPlanPatternMatch.h`; nearly every transformation/verifier pass can use it.
- **Risks/study notes:** `VPBlockUtils` is powerful but low-level: most APIs assume blocks are disconnected, share a parent, or have single specific edges. Misuse can break predecessor/successor symmetry that the verifier later enforces.
