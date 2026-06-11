# Research: sources/llvm-project/llvm/lib/Transforms/Scalar/LoopDeletion.cpp

Source group: `group-006676-66a478ce4095`
Grouped report: `Docs/researches/groups/group-006676-66a478ce4095_research.md`

## `sources/llvm-project/llvm/lib/Transforms/Scalar/LoopDeletion.cpp`
- Purpose: loop pass that deletes dead loops or, failing that, breaks a provably untaken backedge to destroy a loop while preserving side effects/control flow.
- Important symbols/configuration:
  - `EnableSymbolicExecution` flag enables first-iteration symbolic reasoning for backedge breaking.
  - `LoopDeletionResult` and `merge` model pass outcomes.
  - `isLoopDead`: legality for full deletion. Requires LCSSA-based proof that loop-variant values do not escape, no non-droppable side effects, and either mustprogress semantics or computable finite max backedge counts for all subloops.
  - `isLoopNeverExecuted`: cheap local proof that all preheader predecessors branch away from the loop.
  - `getValueOnFirstIteration` and `canProveExitOnFirstIteration`: symbolic execution over RPOT to prove latch edge is dead on iteration 1.
  - `breakBackedgeIfNotTaken`: destroys loop when BTC is zero or symbolic execution proves no first-iteration backedge.
  - `deleteLoopIfDead`: handles “never executes” and “invariant dead loop” deletion paths, including poisoning exit phis when loop is unreachable.
- Dependencies:
  - `ScalarEvolution` for backedge/max-trip reasoning and loop invalidation.
  - `LoopInfo`, `DominatorTree`, optional `MemorySSA`, `OptimizationRemarkEmitter`.
  - CFG helpers from `LoopUtils` such as `breakLoopBackedge` and `deleteDeadLoop`.
- Integration role: cleanup/canonicalization pass that removes semantically redundant loops and simplifies CFG for later passes.
- Risks/limitations:
  - Full deletion requires preheader, dedicated exits, and at most one exit block unless there are none.
  - Symbolic execution intentionally avoids irreducible CFG and only handles a limited instruction set (`BinaryOperator`, `ICmp`, `Select`, `Switch`).
  - Conservative around `undef` branch conditions.
  - May mutate loops by hoisting invariants (`makeLoopInvariant`) even if deletion ultimately fails.
- Study notes:
  - Distinguish two paths: `deleteLoopIfDead` removes the loop body when behavior is irrelevant; `breakBackedgeIfNotTaken` keeps body/control but removes iteration.
  - LCSSA is central: exit phis are the proof boundary for “no loop-variant value escapes”.
  - The mustprogress handling is subtle and important for infinite-loop legality.
