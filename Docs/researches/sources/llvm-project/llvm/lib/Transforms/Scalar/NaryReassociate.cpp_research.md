# Research: sources/llvm-project/llvm/lib/Transforms/Scalar/NaryReassociate.cpp

Source group: `group-006681-c30603f55418`
Grouped report: `Docs/researches/groups/group-006681-c30603f55418_research.md`

## `sources/llvm-project/llvm/lib/Transforms/Scalar/NaryReassociate.cpp`
- Purpose: scalar reassociation pass that rewrites `((a op b) op c)`-style expressions to reuse already-dominating subexpressions, mainly for `add`, `mul`, `gep`, and integer min/max idioms. It is more reuse-driven than the older per-instruction `Reassociate` ranking model.
- Important symbols: `NaryReassociateLegacyPass`, `NaryReassociatePass::run/runImpl/doOneIteration`, `SeenExprs` (SCEV-to-instruction stack), `tryReassociate*` family, `findClosestMatchingDominator`, and `matchAndReassociateMinOrMax`.
- Core algorithm: walk basic blocks in dominator-tree depth-first order, record seen expressions by `ScalarEvolution` form, try to replace an instruction with a new form whose left side is a closest dominating equivalent expression, then iteratively repeat until no more single-use/split opportunities appear.
- GEP handling: `tryReassociateGEP*` only considers sequential indices, avoids foldable GEPs via `TTI->getGEPCost`, checks sign/zero-extension legality, and bails when type-size ratios would require “uglygep”-style handling.
- Dependencies/config: heavy reliance on `ScalarEvolution`, `DominatorTree`, `TargetLibraryInfo`, `TargetTransformInfo`, `AssumptionCache`, `DataLayout`, `PatternMatch`, and dead-inst cleanup via `RecursivelyDeleteTriviallyDeadInstructionsPermissive`.
- Integration role: a CFG-preserving scalar cleanup pass, available in both legacy and new pass managers; preserves CFG analyses and tries to preserve `ScalarEvolutionAnalysis` in the new PM path.
- Risks/limitations: visible TODO says it only really generalizes adds/muls today; min/max reassociation is integer-only; correctness/profitability depends on SCEV equivalence quality, poison reuse checks, one-use splitting, and conservative overflow/sign-extension rules. The code explicitly works around SCEV mismatches caused by weakened `nsw` reasoning.
