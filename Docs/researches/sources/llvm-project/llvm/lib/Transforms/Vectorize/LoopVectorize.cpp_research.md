# Research: sources/llvm-project/llvm/lib/Transforms/Vectorize/LoopVectorize.cpp

This per-file research document was synthesized from completed oversized-file chunk reports.
Source path: `sources/llvm-project/llvm/lib/Transforms/Vectorize/LoopVectorize.cpp`
Chunk count: 2

## Chunk Map

| Order | Bytes | Chunk report |
| --- | --- | --- |
| 1 | 0-262144 | `Docs/researches/chunks/sources/llvm-project/llvm/lib/Transforms/Vectorize/LoopVectorize.cpp/chunk-67dfb2c6dc1b-00001-of-00002_research.md` |
| 2 | 262144-363667 | `Docs/researches/chunks/sources/llvm-project/llvm/lib/Transforms/Vectorize/LoopVectorize.cpp/chunk-67dfb2c6dc1b-00002-of-00002_research.md` |

## Merged Chunk Research

### Chunk 1: `chunk-67dfb2c6dc1b-00001-of-00002`

## `sources/llvm-project/llvm/lib/Transforms/Vectorize/LoopVectorize.cpp`

Partial view of LLVM’s loop vectorizer implementation. This chunk covers front-of-file policy/config, vectorizer/cost-model scaffolding, runtime-check generation, major legality/profitability helpers, and the main planning/execution flow up to the middle of `LoopVectorizationPlanner::executePlan`.

**Purpose**
- Implements the loop vectorization pass that transforms scalar loops into vector IR, with support for epilogues, tail folding, interleaving, runtime alias/SCEV guards, and VPlan-based planning.
- Bridges three major concerns visible here: legality data (`LoopVectorizationLegality`/`PredicatedScalarEvolution`), profitability (`LoopVectorizationCostModel`), and code generation/planning (`InnerLoopVectorizer`, `LoopVectorizationPlanner`, VPlan transforms).

**Important symbols and configuration**
- Global pass identity/statistics: `LV_NAME`, `DEBUG_TYPE`, `LoopsVectorized`, `LoopsAnalyzed`, `LoopsEpilogueVectorized`, `LoopsEarlyExitVectorized`.
- High-impact CLI knobs:
  - Epilogue/tail: `EnableEpilogueVectorization`, `EpilogueVectorizationForceVF`, `EpilogueVectorizationMinVF`, `TailFoldingPolicy`, `EpilogueTailFoldingPolicy`, `ForceTailFoldingStyle`, `EnableWideActiveLaneMask`.
  - Memory/access strategy: `EnableInterleavedMemAccesses`, `EnableMaskedInterleavedMemAccesses`, `VectorizeMemoryCheckThreshold`.
  - Target/cost overrides: `ForceTargetNumScalarRegs`, `ForceTargetNumVectorRegs`, `ForceTargetMaxScalarInterleaveFactor`, `ForceTargetMaxVectorInterleaveFactor`, `ForceTargetInstructionCost`, `SmallLoopCost`.
  - Heuristics/features: `LoopVectorizeWithBlockFrequency`, `EnableLoadStoreRuntimeInterleave`, `EnableIndVarRegisterHeur`, `ForceOrderedReductions`, `PreferPredicatedReductionSelect`, `EnableEarlyExitVectorization`.
  - VPlan path/debugging: `EnableVPlanNativePath`, `VerifyEachVPlan`, `VPlanPrintAfterAll`, `VPlanPrintAfterPasses`, `VPlanBuildOuterloopStressTest`, `EnableLoopInterleaving`, `EnableLoopVectorization`.
- Trip-count helpers:
  - `getSmallConstantTripCount`, `getMaxTCFromNonZeroRange`, `getSmallBestKnownTC` drive many profitability and tail/epilogue decisions, including scalable `vscale`-based counts.

**Key classes and logic**
- `InnerLoopVectorizer`
  - Owns loop-local vectorization state for a chosen `VF`/`UF`.
  - Creates skeleton CFG (`createVectorizedLoopSkeleton`, `createScalarPreheader`) and final PHI fixups (`fixVectorizedLoop`, `fixNonInductionPHIs`).
- Epilogue vectorization types:
  - `EpilogueLoopVectorizationInfo` carries main/epilogue VF/UF and reused state.
  - `InnerLoopAndEpilogueVectorizer`, `EpilogueVectorizerMainLoop`, `EpilogueVectorizerEpilogueLoop` split two-pass main-loop/epilogue-loop construction.
- `LoopVectorizationCostModel`
  - Central profitability engine. Tracks widening/scalarization decisions per `(Instruction, VF)` and per call.
  - Key enums/state: `EpilogueLowering`, `InstWidening`, `WideningDecisions`, `CallWideningDecisions`, `Uniforms`, `Scalars`, `ForcedScalars`, `InstsToScalarize`.
  - Visible responsibilities:
    - Select max feasible VF: `computeMaxVF`.
    - Choose memory strategy: widen vs interleave vs gather/scatter vs scalarize.
    - Choose call strategy: scalarize vs vector variant vs intrinsic.
    - Model predication/tail folding costs: `isScalarWithPredication`, `isPredicatedInst`, `getDivRemSpeculationCost`, `setTailFoldingStyle`.
    - Compute scalar/vector costs: `expectedCost`, `getInstructionCost`, `getMemoryInstructionCost`, `getReductionPatternCost`.
- `GeneratedRTChecks`
  - Builds temporary SCEV and memory runtime-check blocks purely to cost them, then detaches them until vectorization is committed.
  - Enforces a hard compile-time guard via `VectorizeMemoryCheckThreshold`.
  - Knows how to discount memory-check cost when checks are outer-loop invariant and likely hoisted.
- `LoopVectorizationPlanner`
  - Plans candidate VFs, builds VPlans, computes best VF, optionally selects epilogue plans, and executes the winning VPlan.
  - Visible planning flow:
    - `plan` gathers ignored values, max VFs, per-VF widening/scalarization info, then builds VPlans.
    - `computeBestVF` compares scalar baseline against vector candidates with optional register-pressure costs.
    - `executePlan` runs a long VPlan transform pipeline before CFG materialization.

**Dependencies and integration role**
- Heavily coupled to LLVM analyses and target hooks:
  - `PredicatedScalarEvolution`, `ScalarEvolution`, `LoopAccessInfo`, `LoopInfo`, `DominatorTree`, `OptimizationRemarkEmitter`, `BlockFrequencyInfo`.
  - `TargetTransformInfo` is the main target-specific profitability oracle.
  - VPlan infrastructure is pervasive: `VPlan`, `VPRecipeBuilder`, `VPTransformState`, `VPlanTransforms`, `VPlanVerifier`, type/cost analyses.
- Integration point in the pipeline:
  - Consumes legality and cost information, emits optimization remarks, materializes vector IR, and updates loop metadata/profile state.
  - Outer-loop support is gated through VPlan-native logic and explicit-hint checks (`isExplicitVecOuterLoop`, `collectSupportedLoops`).

**Risks and sharp edges visible in this chunk**
- Large policy surface: many hidden flags can radically alter behavior and are easy to misread in tests.
- Cost model is mixed legacy/VPlan:
  - Several comments mark legacy CSE/costing paths as transitional.
  - `precomputeCosts` explicitly compensates for known mismatches between legacy instruction costing and generated VPlan recipes.
- Scalable-vector support is incomplete/conditional:
  - Some scalarization paths are invalid for scalable VFs.
  - Interleaving, gap-masking, EVL tail folding, and some epilogue cases have explicit restrictions/fallbacks.
- Epilogue/tail-folding logic is delicate:
  - Decisions depend on trip-count exactness, latch-only exits, mask legality, interleave-group constraints, and optsize.
- Runtime-check generation has compile-time and correctness sensitivity:
  - Too many pointer checks disables vectorization.
  - Check blocks are temporarily split/unlinked/relinked, so CFG/DT/LI consistency matters.
- Several TODO/FIXME markers indicate known limitations:
  - unsupported header PHIs for epilogue vectorization,
  - incomplete outer-loop/interleave/FindLast/fixed-order recurrence support,
  - emulated masked-memref costing hack,
  - legacy CSE slated for removal.

**Study notes**
- Read this file alongside `LoopVectorizationLegality.h`, `LoopVectorizationPlanner.h`, and VPlan recipe/transform headers; this file is the coordinator, not the whole story.
- For understanding profitability, trace one instruction through:
  - `collectNonVectorizedAndSetWideningDecisions`
  - `setCostBasedWideningDecision`
  - `collectLoopUniforms` / `collectLoopScalars`
  - `getInstructionCost`.
- For tail handling, follow:
  - `computeMaxVF`
  - `setTailFoldingStyle`
  - `requiresScalarEpilogue`
  - epilogue plan selection/execution.
- For execution, `executePlan` is the main handoff from abstract VPlan to concrete IR; this chunk shows the transform pipeline order, which is important for debugging plan validity and cost mismatches.

### Chunk 2: `chunk-67dfb2c6dc1b-00002-of-00002`

## `sources/llvm-project/llvm/lib/Transforms/Vectorize/LoopVectorize.cpp`

**Purpose:** This chunk covers the late planning, VPlan recipe construction, cost gating, epilogue-vectorization setup, CFG connection, and pass-manager integration for LLVM’s loop vectorizer.

**Important symbols/configuration:**
- `VPRecipeBuilder`: converts scalar `VPInstruction`s into widening, replication, memory, induction, histogram, cast, GEP, and reduction-related recipes.
- `LoopVectorizationPlanner::buildVPlans` / `tryToBuildVPlan`: build and specialize VPlans across VF ranges, apply VPlan transforms, clamp VF ranges, and attach recipes.
- `addReductionResultComputation`: materializes final reduction values in the middle block, handles `AnyOf`, `FindIV`, truncation/extension, predicated selects, and reduction start vectors.
- `getEpilogueLowering` / `getEpilogueTailLowering`: decide scalar epilogue vs tail folding based on opt-size, loop hints, command-line policies, TTI hooks, and epilogue-vectorization support.
- `LoopVectorizePass::processLoop`: main per-loop legality, profitability, diagnostics, VPlan selection, runtime-check generation, and execution path.
- `LoopVectorizePass::run`: new pass manager entry point; obtains analyses and preserves `LoopAnalysis`, `DominatorTreeAnalysis`, `ScalarEvolutionAnalysis`, and `LoopAccessAnalysis` after changes.
- Visible knobs include `TailFoldingPolicy`, `EpilogueTailFoldingPolicy`, `EnableEpilogueVectorization`, `EnableEarlyExitVectorization`, `EnableInterleavedMemAccesses`, `ForceOrderedReductions`, `TinyTripCountVectorThreshold`, and `VectorizeMemoryCheckThreshold`.

**Dependencies:** The code is tightly coupled to LLVM loop analyses and VPlan infrastructure: `Loop`, `LoopInfo`, `DominatorTree`, `ScalarEvolution`, `PredicatedScalarEvolution`, `LoopAccessInfo`, `LoopVersioning`, `TargetTransformInfo`, `TargetLibraryInfo`, `OptimizationRemarkEmitter`, `AssumptionCache`, `DemandedBits`, `BlockFrequencyInfo`, `InterleavedAccessInfo`, and many `VP*Recipe`/`VPlanTransforms` classes.

**Integration role:** This is the bridge between legality/cost decisions and emitted vector IR. It builds VPlans, transforms them into target-specific recipes, adds runtime/minimum-trip checks, executes selected plans through `InnerLoopVectorizer` or epilogue vectorizers, updates CFG/DominatorTree state, and emits optimization remarks.

**Risks and sharp edges:**
- VF range clamping is central; wrong clamping can attach recipes to invalid VF ranges.
- Epilogue vectorization is delicate: it reuses expanded SCEVs, rewrites resume values, moves PHIs/instructions, redirects runtime-check edges, and repairs scalar resume PHIs.
- Reduction handling is high risk, especially `AnyOf`, `FindIV`, `FindLast`, predicated reductions, truncated reductions, and poison/undef freezing.
- Tail folding policy conflicts are handled defensively, but epilogue tail folding is explicitly reported as unsupported in this path.
- Runtime checks are profitability-gated; invalid or always-failing checks cause bailout.
- Outer-loop vectorization follows a restricted path and asserts runtime checks are not supported there in the native path.
- Many invariants are enforced by assertions, so release builds depend on earlier legality/planning being correct.

**Study notes:**
- Start with `processLoop`; it shows the complete vectorization decision pipeline.
- Then read `buildVPlans` and `tryToBuildVPlan` to understand how scalar VPlan0 becomes candidate vector plans.
- `VPRecipeBuilder` explains how individual scalar operations become vector recipes.
- Epilogue vectorization is split across `preparePlanForMainVectorLoop`, `preparePlanForEpilogueVectorLoop`, and `connectEpilogueVectorLoop`.
- Cost/profitability logic for runtime checks is concentrated in `isOutsideLoopWorkProfitable`.
