# Research: sources/llvm-project/llvm/lib/Transforms/Scalar/LoopSimplifyCFG.cpp

Source group: `group-006678-8e268ceea547`
Grouped report: `Docs/researches/groups/group-006678-8e268ceea547_research.md`

## `sources/llvm-project/llvm/lib/Transforms/Scalar/LoopSimplifyCFG.cpp`
Purpose: loop-local CFG cleanup pass focused on simplifying noncanonical loop control flow to help other loop optimizations, mainly by constant-folding loop terminators and merging trivial blocks.

Important symbols/configuration:
- `EnableTermFolding` gates constant terminator folding.
- Statistics: `NumTerminatorsFolded`, `NumLoopBlocksDeleted`, `NumLoopExitsDeleted`.
- `getOnlyLiveSuccessor()` detects branches/switches with a single runtime-reachable successor.
- `ConstantTerminatorFoldingImpl` performs most analysis and mutation:
  - `analyze()` classifies live/dead loop blocks and exits, fold candidates, irreducible CFG, and whether the loop would be destroyed.
  - `handleDeadExits()` preserves static reachability of now-dead exits by splitting the preheader and inserting a dummy `switch`.
  - `foldTerminators()` replaces foldable terminators with unconditional branches.
  - `deleteDeadLoopBlocks()` updates `LoopInfo`, `DominatorTree`, and optional `MemorySSA`.
- `mergeBlocksIntoPredecessors()` does post-fold trivial block merging.

Dependencies:
- Uses `LoopInfo`, `LoopBlocksDFS`, `DominatorTree`, `DomTreeUpdater`, `ScalarEvolution`, `MemorySSAUpdater`, `BasicBlockUtils`, `LoopUtils`, and profile metadata helpers.
- Requires single-latch loops for the terminator-folding path.

Integration role:
- Runs as a loop pass and can notify `LPMUpdater` when the current loop is deleted.
- Acts as preparatory cleanup for later loop passes by removing constant control-flow noise and dead loop regions while preserving required loop-pass-manager invariants.

Risks:
- Explicitly refuses several cases: irreducible CFG, indirect loop entry without preheader, deletion of the current loop, and cases where blocks survive but stop belonging to the loop.
- Dead exits plus token values can break LCSSA; the pass bails if full token-aware LCSSA is not present.
- The dummy-switch technique preserves static reachability rather than immediate cleanliness; it is a temporary structural workaround.

Study notes:
- This file is unusually careful about `LoopInfo` invariants when removing nested dead loops and when the current loop’s relationship to outer loops changes.
- `handleDeadExits()` is the most distinctive mechanism here: it keeps exit blocks reachable from entry so later loop-pass-manager expectations remain satisfied even after deleting loop-to-exit edges.
