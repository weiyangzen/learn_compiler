# Research: sources/llvm-project/llvm/lib/Transforms/Scalar/LoopBoundSplit.cpp

Source group: `group-006676-66a478ce4095`
Grouped report: `Docs/researches/groups/group-006676-66a478ce4095_research.md`

## `sources/llvm-project/llvm/lib/Transforms/Scalar/LoopBoundSplit.cpp`
- Purpose: loop pass that splits a single innermost loop into a “pre-loop + post-loop” when a non-exit in-loop condition can safely partition the iteration space. The pre-loop gets a tightened upper bound; the cloned post-loop handles remaining iterations.
- Important symbols:
  - `ConditionInfo`: bundles branch/icmp/SCEV facts for either the exit condition or a split candidate.
  - `analyzeICmp`, `calculateUpperBound`, `hasProcessableCondition`: normalize a comparison into affine positive-step AddRec `< bound` form, including `<=` to `< bound+1` rewriting when provably safe.
  - `canSplitLoopBound`: gatekeeper for legality; requires innermost, simplified, LCSSA, safe-to-clone loops with one exiting block and a usable exit `icmp`.
  - `findSplitCandidate`: scans non-latch conditional branches in the loop for a secondary affine bound that is loop-entry-guarded.
  - `splitLoopBound`: performs cloning, rewires exits/preheaders/phis, builds `new.bound = min(exitBound, splitBound)`, forces the split branch true in the first loop and false in the cloned loop, then re-simplifies both loops.
  - `LoopBoundSplitPass::run`: new-PM entry; preserves standard loop analyses on success.
- Dependencies/configuration:
  - Heavy reliance on `ScalarEvolution` and `SCEVAddRecExpr` for induction/bound reasoning.
  - CFG/SSA utilities: `cloneLoopWithPreheader`, `SplitEdge`, `remapInstructionsInBlocks`, `simplifyLoop`, `SCEVExpander`.
  - Requires `LoopInfo`, `DominatorTree`, `LPMUpdater`.
- Integration role: canonicalizing transform intended to expose simpler sub-loops to later optimizations by peeling the region where a branch outcome is known.
- Risks/limitations:
  - Only affine positive constant-step inductions.
  - Only innermost simplified LCSSA loops with a single exiting block.
  - Non-exit candidates only support `<` or `<=`; `!=`/`==` and negative steps are TODOs.
  - Profitability is minimal: only accepts diamond CFG split branches.
  - Manual DT/LI/phi rewrites are intricate; correctness is sensitive to cloned LCSSA handling and exit/latch corner cases.
- Study notes:
  - Read `calculateUpperBound` first to understand the accepted compare forms.
  - Then follow `splitLoopBound` in three phases: clone post-loop, patch inter-loop phis/branches, rebuild bounds and canonicalize.
  - `ExitingCondLCSSAPhi` is the key bridge value for deciding whether post-loop execution is needed.
