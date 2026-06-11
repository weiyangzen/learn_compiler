# Research: sources/llvm-project/llvm/unittests/IR/DominatorTreeBatchUpdatesTest.cpp

Source group: `group-007247-b02021be6070`
Grouped report: `Docs/researches/groups/group-007247-b02021be6070_research.md`

## `sources/llvm-project/llvm/unittests/IR/DominatorTreeBatchUpdatesTest.cpp`
Purpose: checks batched dominator/postdominator update legalization and correctness after applying grouped CFG edits.

Important symbols/configuration: aliases `CFGInsert/CFGDelete`, `Insert/Delete`, `DomUpdate`; helper `ToDomUpdates`; `cfg::LegalizeUpdates`; `DominatorTree::applyUpdates`, `PostDominatorTree::applyUpdates`; `CFGBuilder`/`CFGHolder` scaffolding; randomized update-order coverage via `std::shuffle`.

Dependencies: custom `CFGBuilder.h`, `llvm/IR/Dominators.h`, `llvm/Analysis/PostDominators.h`, `GenericDomTreeConstruction.h`, gtest, `<random>`.

Integration role: exercises the batch-update pathway rather than per-edge incremental APIs. It ensures update normalization, postdom reversal handling, and correctness on awkward CFGs such as infinite loops and dead/unreachable regions.

Risks: correctness depends on the mapping between textual CFG updates and real `BasicBlock*` identities created by `CFGBuilder`. Postdom legalization intentionally reverses edges; that semantic difference is easy to mishandle. Randomized tests are deterministic only because the generator seed is fixed.

Study notes: compare `LegalizeDomUpdates` and `LegalizePostDomUpdates` first to see the update canonicalization contract. Then read the “InfiniteLoop” and “DeadBlocks” cases for the hard CFG patterns this path is expected to survive.
