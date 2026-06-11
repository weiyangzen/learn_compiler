# Research: sources/llvm-project/llvm/lib/Transforms/Vectorize/VPlanUtils.cpp

Source group: `group-006703-8febe1c517d3`
Grouped report: `Docs/researches/groups/group-006703-8febe1c517d3_research.md`

## `sources/llvm-project/llvm/lib/Transforms/Vectorize/VPlanUtils.cpp`
- **Purpose:** Implements reusable VPlan analysis/helpers: lane/part usage queries, SCEV conversion, uniformity checks, address/cost helpers, CFG helpers, and targeted pattern recovery.
- **Important symbols and logic:**
  - Usage predicates: `onlyFirstLaneUsed`, `onlyFirstPartUsed`, `onlyScalarValuesUsed`.
  - SCEV bridging:
    - `getOrCreateVPValueForSCEVExpr` creates live-ins or `VPExpandSCEVRecipe`.
    - `getSCEVExprForVPValue` reconstructs SCEV from VPlan patterns, including arithmetic, casts, intrinsics (`umax/smax/umin/smin/abs`), GEPs, inductions, derived IVs, and scalar IV steps.
    - `VPBuilder::VPSCEVExpander::expand` lowers a small subset of SCEVs back into VP recipes.
  - Mask/uniformity helpers: `isHeaderMask`, `isSingleScalar`, `isUniformAcrossVFsAndUFs`, `findHeaderMask`.
  - CFG/memory helpers: `getFirstLoopHeader`, `getMemoryLocation`, `findCanonicalIVIncrement`, `findComputeReductionResult`, `isUsedByLoadStoreAddress`.
- **Dependencies/integration:** Ties VPlan to `ScalarEvolution`, `PredicatedScalarEvolution`, memory metadata, dominance notions, and vectorizer cost modeling. These helpers are used by both transforms and verification.
- **Notable conservative logic:**
  - `poisonGuaranteesUB` and `propagatesPoisonFromRecipeOp` try to justify SCEV rewrites only when poison would reliably become UB through memory addresses.
  - `getRecipesForUncountableExit` only matches a narrow, load-based pattern for uncountable exits.
  - `isAddressSCEVForCost` allows only loop-invariant or affine/additive address forms suitable for TTI cost queries.
- **Risks/study notes:**
  - `getSCEVExprForVPValue` is intentionally partial; unsupported recipes return `SCEVCouldNotCompute`, so callers must tolerate fallback.
  - Uniformity and mask recognition are heuristic/pattern-based rather than first-class typed properties, so later rewrites can invalidate expectations if patterns change.
