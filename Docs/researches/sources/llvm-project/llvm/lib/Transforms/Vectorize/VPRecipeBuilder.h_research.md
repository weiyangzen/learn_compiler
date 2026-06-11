# Research: sources/llvm-project/llvm/lib/Transforms/Vectorize/VPRecipeBuilder.h

Source group: `group-006699-2d1d9ebd02ee`
Grouped report: `Docs/researches/groups/group-006699-2d1d9ebd02ee_research.md`

## `sources/llvm-project/llvm/lib/Transforms/Vectorize/VPRecipeBuilder.h`
- Purpose: declares the helper responsible for turning IR/VPlan instructions into concrete VPlan recipes during loop vectorization planning.
- Important symbols: constructor stores `VPlan`, legality, cost model, and `VPBuilder`; private helpers include `shouldWiden`, `tryToOptimizeInductionTruncate`, and `tryToWiden`; public entry points include `tryToCreateWidenNonPhiRecipe`, `tryToWidenMemory`, `widenIfHistogram`, `replaceWithFinalIfReductionStore`, and `handleReplication`.
- Dependencies/configuration: depends on loop-vectorizer planning types (`LoopVectorizationPlanner`, `VPlan`, legality/cost-model classes, `VFRange`, `HistogramInfo`).
- Integration role: front-end recipe selection layer for LLVM’s loop vectorizer, separate from SandboxVectorizer.
- Risks/study notes: header exposes the decision surface but not implementations; widening and replication decisions are range-sensitive via `VFRange`.
