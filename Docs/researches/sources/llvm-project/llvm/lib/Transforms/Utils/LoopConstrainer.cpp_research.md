# Research: sources/llvm-project/llvm/lib/Transforms/Utils/LoopConstrainer.cpp

Source group: `group-006691-e40f144b23d7`
Grouped report: `Docs/researches/groups/group-006691-e40f144b23d7_research.md`

## `sources/llvm-project/llvm/lib/Transforms/Utils/LoopConstrainer.cpp`

- Purpose: rewrites a canonical loop into up to three loops (`preloop`, constrained `main`, `postloop`) so the main loop runs only over a safe subrange of the original iteration space, primarily to avoid IV-overflow hazards while preserving semantics.
- Important symbols/config:
  - `ClonedLoopTag` metadata marks cloned latch terminators to avoid recloning.
  - Safety predicates: `isLoopEntryGuardedByCond`, `isSafeIncreasingBound`, `isSafeDecreasingBound`, `getNarrowestLatchMaxTakenCountEstimate`.
  - `LoopStructure::parseLoopStructure` is the gatekeeper: requires LoopSimplify form, single latch, conditional latch branch with integral `icmp`, affine `SCEVAddRec` induction, computable latch max count, and safe normalized predicates/bounds.
  - `DisableAllLoopOptsOnLoop` stamps loop metadata to disable unroll/vectorize/LICM-versioning/distribution on cloned slow-path loops.
  - `LoopConstrainer` methods:
    - `cloneLoop` clones blocks and LCSSA exit PHI inputs.
    - `changeIterationSpaceEnd` rewires preheader/latch/exit control flow, inserts `.exit.selector` and `.pseudo.exit`, and synthesizes PHIs carrying latest header values plus `indvar.end`.
    - `rewriteIncomingValuesForPHIs`, `createPreheader`, `createClonedLoopStructure`, `run`.
- Dependencies/integration:
  - Depends on `LoopInfo`, `ScalarEvolution`, `SCEVExpander`, `DominatorTree`, loop-cloning utilities, LCSSA formation, and `simplifyLoop`.
  - Integration role is a restructuring pass utility: it clones loops, recalculates DT, rebuilds loop tree entries, then canonicalizes all produced loops.
- Risks:
  - Legality is tightly coupled to SCEV reasoning. Unsupported predicates, unavailable loop-entry invariants, non-affine IVs, missing nowrap facts, or unsafe bound arithmetic reject transformation.
  - `run()` fully recalculates dominators after CFG surgery, implying the transformation is invasive and not cheaply incremental.
  - Only signed-main-loop `nsw` strengthening is added at the end; unsigned strengthening is explicitly not implemented.
  - Cloned pre/post loops are intentionally optimization-disabled; this preserves correctness/profitability assumptions but can hide follow-on opportunities.
- Study notes:
  - `parseLoopStructure` is the semantic model: it normalizes “next-value latch compare” loops into `(start, step, exit-at, signedness, direction)`.
  - `changeIterationSpaceEnd` is the core CFG template to understand; it converts one loop into a subloop with guarded entry and a selector deciding between continuation and real exit.
  - The file assumes LoopSimplify + LCSSA discipline and repairs both after cloning; that is central to how exit PHIs are handled.
