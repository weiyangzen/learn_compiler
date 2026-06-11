# Research: sources/llvm-project/llvm/lib/Transforms/Vectorize/VPlanTransforms.h

Source group: `group-006703-8febe1c517d3`
Grouped report: `Docs/researches/groups/group-006703-8febe1c517d3_research.md`

## `sources/llvm-project/llvm/lib/Transforms/Vectorize/VPlanTransforms.h`
- **Purpose:** Declares the main VPlan-to-VPlan transformation surface for LLVM loop vectorization. It acts as the catalog of construction, legalization, optimization, lowering, and CFG-shaping passes applied to `VPlan`.
- **Important symbols/configuration:**
  - `VPlanTransforms::runPass` wraps pass execution with optional debug printing and validation.
  - CLI/debug controls: `VerifyEachVPlan`, `EnableWideActiveLaneMask`, and in debug/dump builds `VPlanPrintAfterAll`, `VPlanPrintAfterPasses`, `VPlanPrintVectorRegionScope`.
  - Convenience macros: `RUN_VPLAN_PASS`, `RUN_VPLAN_PASS_NO_VERIFY`.
  - `buildVPlan0` defines the initial plain-CFG plan skeleton around the original scalar loop.
- **API surface by role:**
  - Plan construction/shape: `buildVPlan0`, `createLoopRegions`, `dissolveLoopRegions`, `expandBranchOnTwoConds`.
  - Phi/reduction handling: `createHeaderPhiRecipes`, `createInLoopReductionRecipes`, `handleMultiUseReductions`, `handleMaxMinNumReductions`, `handleFindLastReductions`, `createPartialReductions`.
  - Control-flow/tail handling: `handleEarlyExits`, `handleUncountableEarlyExits`, `foldTailByMasking`, `introduceMasksAndLinearize`, `addMiddleCheck`, `addIterationCountCheckBlock`.
  - Unrolling/replication/lane shape: `unrollByUF`, `replicateByVF`, `addActiveLaneMask`, `addExplicitVectorLength`, `convertToVariableLengthStep`.
  - Recipe/lowering pipeline: `convertToAbstractRecipes`, `convertToConcreteRecipes`, `tryToConvertVPInstructionsToVPRecipes`, `makeMemOpWideningDecisions`, `makeCallWideningDecisions`, `makeScalarizationDecisions`.
  - Cleanups/optimizations: `optimize`, `simplifyRecipes`, `cse`, `removeDeadRecipes`, `mergeBlocksIntoPredecessors`, `removeBranchOnConst`.
- **Dependencies/integration:** Depends on core VPlan IR (`VPlan.h`), verifier (`VPlanVerifier.h`), SCEV/PSE, TTI/TLI, loop analysis, and LLVM command-line/debug infrastructure. This header is the orchestration point other vectorizer components call into.
- **Risks/study notes:** This is declarative only, but the breadth of the API shows VPlan is transformed in many staged, stateful steps. Correctness depends heavily on pass ordering, verification, and whether a plan is still plain CFG, region-based, EVL-based, or already partially lowered.
