# Research: sources/llvm-project/llvm/lib/Transforms/Scalar/LoopSink.cpp

Source group: `group-006678-8e268ceea547`
Grouped report: `Docs/researches/groups/group-006678-8e268ceea547_research.md`

## `sources/llvm-project/llvm/lib/Transforms/Scalar/LoopSink.cpp`
Purpose: performs the inverse of LICM for profiled code by sinking loop-invariant instructions from a loop preheader into colder blocks inside the loop when that reduces expected execution cost enough to justify duplication.

Important symbols/configuration:
- Statistics: `NumLoopSunk`, `NumLoopSunkCloned`.
- CLI knobs: `SinkFrequencyPercentThreshold` penalizes cloning-based sinking; `MaxNumberOfUseBBsForSinking` caps search cost.
- `adjustedSumFreq()` computes frequency with a cloning “tax” when multiple sink sites are needed.
- `findBBsToSinkInto()` searches cold loop blocks for a minimum-frequency dominating cover of all use blocks.
- `sinkInstruction()` handles placement, cloning, dominated-use rewrites, and MemorySSA updates.
- `sinkLoopInvariantInstructions()` scans preheader instructions in reverse order and uses LICM legality helpers (`canSinkOrHoistInst`) before sinking.

Dependencies:
- Uses `AAResults`, `LoopInfo`, `DominatorTree`, `BlockFrequencyInfo`, `MemorySSAUpdater`, `replaceDominatedUsesWith`, and LICM support (`SinkAndHoistLICMFlags`).
- Requires real profile data; the pass exits immediately without `F.hasProfileData()`.

Integration role:
- Function pass over loops in bottom-up order (`LI.getLoopsInPreorder()` then reverse pop).
- Complements LICM by moving preheader work back into cold paths when profiles say hoisting was not globally profitable.
- Preserves CFG analyses and MemorySSA on change.

Risks:
- Profile-driven only; static profiles are intentionally rejected as potentially suboptimal.
- Refuses instructions with loop-external uses, PHI uses from the preheader, too many use blocks, or sink targets lacking valid insertion points.
- Multi-target sinking grows code size; profitability is heuristic and driven by block frequency plus the percent-threshold tax.

Study notes:
- Sinking may either move the original instruction once or clone it into multiple blocks, then rewrite uses by block and domination.
- Reverse preheader traversal matters: later instructions must sink first so earlier dependencies can become sinkable afterward.
- Although it uses LICM legality checks, its optimization objective is frequency minimization, not just dominance or speculation safety.
