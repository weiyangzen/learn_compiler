# Research: sources/llvm-project/llvm/lib/Transforms/Vectorize/VPlanConstruction.cpp

Source group: `group-006701-5857a15ce9dc`
Grouped report: `Docs/researches/groups/group-006701-5857a15ce9dc_research.md`

## `sources/llvm-project/llvm/lib/Transforms/Vectorize/VPlanConstruction.cpp`
- Purpose: builds the initial plain-CFG `VPlan` from loop IR, then incrementally rewrites it into the vectorizer’s working skeleton with canonical IVs, loop regions, scalar fallback wiring, recurrence/reduction recipes, tail-folding support, early-exit handling, and specialized reduction transforms.
- Core builder: `PlainCFGBuilder` owns `Plan`, a `VPBuilder`, `BB2VPBB`, `IRDef2VPValue`, and delayed-fix state for header phis. `buildPlainCFG()` creates VP basic blocks in loop RPO, mirrors predecessor/successor order from IR, materializes VP instructions, then fixes header/exit phi operands once all blocks exist.
- Important construction details:
  - `getOrCreateVPOperand()` treats non-loop or non-instruction defs as live-ins via `Plan->getOrAddLiveIn`.
  - `createVPInstructionsForVPBB()` has bespoke lowering for conditional branches, switches, phis, casts, and loads; most other IR instructions become generic `createNaryOp(...)`.
  - Loop-versioning alias metadata is preserved for loads/stores through `VPIRMetadata`.
- Skeleton formation: `addInitialSkeleton()` canonicalizes header/latch order, inserts `vector.ph`, `middle.block`, `scalar.ph`, creates trip-count VP values from SCEV, wires scalar resume phis, and inserts extracts for vector live-outs consumed by exits.
- Major transforms in this file:
  - `addCanonicalIVRecipes()` creates the canonical vector IV phi/increment and latch `BranchOnCount`.
  - `createHeaderPhiRecipes()` replaces plain `VPPhi` nodes with induction, reduction, or first-order-recurrence header recipes.
  - `createInLoopReductionRecipes()`, `handleMaxMinNumReductions()`, `handleFindLastReductions()`, and `handleMultiUseReductions()` rewrite specific recurrence/reduction patterns into more codegen-oriented VP recipes.
  - `createLoopRegions()`, `foldTailByMasking()`, `handleEarlyExits()`, `addMiddleCheck()`, and iteration-check helpers reshape control flow around vector/scalar execution.
- Key dependencies: `VPlan`, `VPlanCFG`, `VPlanDominatorTree`, `VPlanPatternMatch`, `VPlanUtils`, `ScalarEvolution`, `LoopVersioning`, `LoopBlocksRPO`, and LLVM IR analyses like dereferenceability checks.
- Integration role: this is the main “IR loop -> structured VPlan” bridge for loop vectorization. Later costing, legality-sensitive transforms, and code generation depend on the canonical block/phi ordering and recipe kinds established here.
- Risks:
  - Many transforms are order-sensitive and rely on predecessor ordering matching IR; phi operand swapping/canonicalization is easy to break.
  - Several paths assume single-def recipes, two-operand header phis, or specific pattern shapes and bail out or assert otherwise.
  - Tail-folding and recurrence rewrites mutate uses aggressively; incorrect dominance or insertion points would silently corrupt VPlan semantics.
  - Some TODOs mark known gaps: debug intrinsic modeling, better fixed-order recurrence representation, stronger VPlan-only legality detection.
- Study notes: read in this order: `PlainCFGBuilder` -> `canonicalHeaderAndLatch`/`createLoopRegion` -> `addInitialSkeleton` -> `createHeaderPhiRecipes` -> reduction-specialization helpers -> tail/early-exit handling. The repeated use of `VPlanPatternMatch` is a good map of expected VPlan idioms.
