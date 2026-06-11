# Research: sources/llvm-project/llvm/lib/Transforms/Scalar/LoopFuse.cpp

Source group: `group-006676-66a478ce4095`
Grouped report: `Docs/researches/groups/group-006676-66a478ce4095_research.md`

## `sources/llvm-project/llvm/lib/Transforms/Scalar/LoopFuse.cpp`
- Purpose: function pass that fuses adjacent, control-flow-equivalent loops with identical trip counts and safe inter-loop dependences.
- Important symbols/configuration:
  - CLI knob: `loop-fusion-peel-max-count` allows peeling the first loop to equalize constant trip counts.
  - `FusionCandidate`: cached loop view used throughout fusion: preheader/header/exiting/exit/latch, guard branch, memory read/write instruction lists, peeling capability, validity checks, and diagnostics.
  - `LoopDepthTree`: iterates loops level by level so fusion works on siblings at the same nesting depth and tracks removed loops.
  - `LoopFuser::collectFusionCandidates`: builds lists of strictly adjacent eligible candidates.
  - `haveIdenticalTripCounts`: compares SCEV backedge counts; optionally computes constant trip-count difference for peeling.
  - `dependencesAllowFusion`: uses `DependenceAnalysis` to reject backward loop-carried inter-loop dependences or direct SSA def-use across loops.
  - `collectMovablePreheaderInsts`, `canHoistInst`, `canSinkInst`, `movePreheaderInsts`: salvage non-empty second-loop preheaders by hoisting/sinking movable instructions.
  - `performFusion` and `fuseGuardedLoops`: rewire CFG, patch phi nodes, delete redundant guard/preheader/exit blocks, merge loop blocks/children, update DT/PDT/LI/SE, and optionally merge latches.
- Dependencies:
  - `DependenceAnalysis`, `ScalarEvolution`, `LoopInfo`, `DominatorTree`, `PostDominatorTree`, `AssumptionCache`, `TargetTransformInfo`, `OptimizationRemarkEmitter`.
  - Uses `LoopPeel`, `LoopSimplify`, `CodeMoverUtils`, `DomTreeUpdater`.
- Integration role: loop-structure optimization to improve locality and reduce loop overhead by combining compatible sibling loops.
- Risks/limitations:
  - Requires simplify form, rotated loops, computable loop-invariant trip counts, no volatile access, no throwing instructions, no address-taken BBs.
  - Profitability is effectively stubbed: `isBeneficialFusion` always returns true.
  - Guarded and unguarded loops cannot mix; guarded loops need identical guard structure unless peeling resolves constant trip-count mismatch.
  - Dependence handling is conservative and partly incomplete (`pred/succ` dependence TODO).
  - CFG surgery is complex, especially phi repair when forcing exit-from-first-loop into second-loop header.
- Study notes:
  - The pass is organized around candidate lists of already-adjacent loops; it does not search arbitrary reorderings.
  - Fusion legality is split cleanly: structural candidate validity, adjacency/CFE, trip-count conformity, dependence safety, then preheader mobility.
  - `performFusion` and `fuseGuardedLoops` are parallel implementations; compare them to understand how guards alter CFG rewiring.
