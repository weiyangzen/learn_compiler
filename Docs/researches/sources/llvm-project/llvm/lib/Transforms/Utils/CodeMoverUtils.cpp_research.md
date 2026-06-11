# Research: sources/llvm-project/llvm/lib/Transforms/Utils/CodeMoverUtils.cpp

Source group: `group-006688-74210b2df8a4`
Grouped report: `Docs/researches/groups/group-006688-74210b2df8a4_research.md`

## `sources/llvm-project/llvm/lib/Transforms/Utils/CodeMoverUtils.cpp`
- Purpose: provides legality checks and helpers for moving instructions or whole basic-block contents within a function without breaking dominance, post-dominance, or memory-dependence constraints.
- Important symbols: `isSafeToMoveBefore(Instruction, ...)`, `isSafeToMoveBefore(BasicBlock, ...)`, `moveInstructionsToTheBeginning`, `moveInstructionsToTheEnd`, `nonStrictlyPostDominate`, `isReachedBefore`. Statistics track rejected moves: dependences, exceptions, PHIs, terminators.
- Dependencies: requires `DominatorTree`, `PostDominatorTree`, `DependenceInfo`, `ScalarEvolution`, and `ValueTracking` speculative-execution checks. If `PDT` or `DI` is missing, motion is rejected.
- Integration role: utility layer for transforms that want conservative block-local or cross-block code motion without re-deriving full legality logic.
- Risks: intentionally conservative. It rejects PHIs/terminators and can block valid moves if analyses are absent. Safety depends on `DependenceInfo` precision and on correct reachability reasoning via dominance plus post-dominance.
- Study notes: the main algorithm computes instructions between source and destination, then checks use/operand dominance, exception/synchronization barriers, and memory dependences. `CheckForEntireBlock` relaxes some same-block use/def constraints for bulk block motion.
