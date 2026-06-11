# Research: sources/llvm-project/llvm/lib/Transforms/Utils/MoveAutoInit.cpp

Source group: `group-006694-af42f9f8d943`
Grouped report: `Docs/researches/groups/group-006694-af42f9f8d943_research.md`

## `sources/llvm-project/llvm/lib/Transforms/Utils/MoveAutoInit.cpp`
Purpose: function pass that moves stores/memintrinsics marked with `"auto-init"` metadata from the entry block closer to actual clobbering uses, potentially removing unnecessary execution on cold/control-dependent paths.

Important symbols/configuration: `MoveAutoInitThreshold` limits MemorySSA user exploration per candidate; `hasAutoInitMetadata()` identifies annotated instructions; `writeToAlloca()` restricts candidates to writes into allocas; `usersDominator()` computes a safe dominated placement based on clobbering MemorySSA users and alias checks.

Dependencies/integration: relies on `DominatorTree`, `MemorySSA`, `MemorySSAUpdater`, `BatchAAResults`, CFG traversal, and `VerifyMemorySSA`. `MoveAutoInitPass::run()` preserves DT, MemorySSA, and CFG analyses when changed.

Risks: only entry-block annotated writes are considered; volatile writes are skipped; cycle handling is conservative and may give up on profitable motion; catchswitch blocks are specially avoided because of EH structural constraints. The threshold can cause non-moves on large MemorySSA fanouts.

Study notes: the pass is careful to avoid introducing extra executions, especially around loops. The reverse-order move plus `MemorySSAUpdater::moveToPlace()` maintains relative order and SSA consistency.
