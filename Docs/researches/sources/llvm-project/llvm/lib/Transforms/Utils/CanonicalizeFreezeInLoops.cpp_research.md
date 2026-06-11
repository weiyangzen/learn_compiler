# Research: sources/llvm-project/llvm/lib/Transforms/Utils/CanonicalizeFreezeInLoops.cpp

Source group: `group-006687-57c3fc2f22c2`
Grouped report: `Docs/researches/groups/group-006687-57c3fc2f22c2_research.md`

## `sources/llvm-project/llvm/lib/Transforms/Utils/CanonicalizeFreezeInLoops.cpp`
- Purpose: moves certain `freeze` operations out of loops, specifically around induction-variable update chains, so ScalarEvolution can reason about the recurrence more effectively.
- Important symbols: `CanonicalizeFreezeInLoopsImpl::run`, `InsertFreezeAndForgetFromSCEV`, `FrozenIndPHIInfo`, `canHandleInst`. The legacy `LoopPass` and new-pass-manager wrapper are both present.
- Dependencies: `InductionDescriptor::isInductionPHI`, `ScalarEvolution`, `DominatorTree`, `LoopInfo`, `LoopSimplify`, and `isGuaranteedNotToBeUndefOrPoison`.
- Integration role: canonicalization pass for loop-analysis friendliness. It rewrites induction PHIs and step instructions so loop-local freezes disappear, poison-generating flags are dropped if necessary, and compensating freezes are inserted in the preheader.
- Risks: semantics depend on poison handling. The pass only handles add/sub/mul stepping ops and explicitly drops poison-generating flags before pushing freezes through. It requires LoopSimplify form and updates `ScalarEvolution` incrementally via `forgetValue`.
- Study notes: candidate discovery is based on actual `FreezeInst` users of either the induction PHI or its step instruction. The transformation is intentionally narrow: if the step value is computed inside the loop, the PHI is skipped to avoid reintroducing another freeze in-loop.
