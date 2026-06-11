# Research: sources/llvm-project/llvm/unittests/Analysis/DomTreeUpdaterTest.cpp

Source group: `group-007226-df25b03a6d9c`
Grouped report: `Docs/researches/groups/group-007226-df25b03a6d9c_research.md`

## `sources/llvm-project/llvm/unittests/Analysis/DomTreeUpdaterTest.cpp`
Purpose: broad behavioral coverage for `DomTreeUpdater` in eager and lazy modes, including block deletion, entry replacement, deduplication, critical-edge handling, and post-inlining CFG surgery.

- Important symbols: `DomTreeUpdater`, `DominatorTree`, `PostDominatorTree`, `applyUpdates`, `applyUpdatesPermissive`, `deleteBB`, `callbackDeleteBB`, `flush`, `recalculate`, `splitCriticalEdge`.
- Dependencies: IR parser, CFG/IR mutation utilities, `InlineFunction`, `SplitAllCriticalEdges`, `BasicBlockUtils`, `Cloning`, `PostDominators`.
- Integration role: specifies how DTU queues or immediately applies CFG updates, when block deletion is immediate vs deferred, how duplicate/invalid updates are filtered, and how DT/PDT pending states interact in lazy mode.
- Risks: many assertions depend on precise ordering of “mutate CFG first, then tell DTU.” Violating that ordering is a real pass author hazard and is repeatedly emphasized by comments.
- Study notes: the inline/reachability tests are valuable for tricky EH CFGs; they show that dominance updates after inlining can require stepwise edge insert/delete handling rather than naive full replacement assumptions.
