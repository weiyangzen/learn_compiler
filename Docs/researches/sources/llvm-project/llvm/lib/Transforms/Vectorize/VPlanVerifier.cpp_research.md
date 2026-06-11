# Research: sources/llvm-project/llvm/lib/Transforms/Vectorize/VPlanVerifier.cpp

Source group: `group-006703-8febe1c517d3`
Grouped report: `Docs/researches/groups/group-006703-8febe1c517d3_research.md`

## `sources/llvm-project/llvm/lib/Transforms/Vectorize/VPlanVerifier.cpp`
- **Purpose:** Implements `verifyVPlanIsValid`, checking structural, dominance, typing, and recipe-specific invariants for VPlan.
- **Important symbols and checks:**
  - Internal `VPlanVerifier` uses `VPDominatorTree` and `VPTypeAnalysis`.
  - `verifyPhiRecipes` enforces phi clustering at block start, restricts `VPHeaderPHIRecipe` to headers, checks `VPCurrentIterationPHIRecipe` ordering, and limits `VPActiveLaneMaskPHIRecipe` count in non-unrolled plans.
  - `verifyLastActiveLaneRecipe` requires operands to be prefix masks, either header masks or EVL-style monotonic comparisons.
  - `verifyRecipeTypes` checks stored scalar types against operand-derived expectations for selected recipe classes.
  - `verifyVPBasicBlock` checks use-before-def/dominance, `VPIRInstruction` placement, inferred scalar types, and `VPScalarIVStepsRecipe` operand counts.
  - Region/CFG checks: `verifyBlock`, `verifyBlocksInRegion`, `verifyRegion`, `verifyRegionRec`.
- **Integration role:** This is the main correctness gate used by `VPlanTransforms::runPass` when `VerifyEachVPlan` is enabled. It encodes the invariants most transformation code assumes.
- **Notable special cases:**
  - `MaskedCond` users are tolerated before later linearization.
  - Some exit-block uses are permitted when a block contains `MaskedCond`.
  - Plain-CFG top-level loop structure is validated differently from region-based plans.
- **Risks/study notes:**
  - Verification is not purely generic; it bakes in current structural expectations of the vectorizer pipeline.
  - Several exceptions exist for transitional states, so a plan may be “valid” only relative to expected future rewrites.
