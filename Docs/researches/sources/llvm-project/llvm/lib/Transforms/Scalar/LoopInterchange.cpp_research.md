# Research: sources/llvm-project/llvm/lib/Transforms/Scalar/LoopInterchange.cpp

Source group: `group-006677-3b8963cdd80e`
Grouped report: `Docs/researches/groups/group-006677-3b8963cdd80e_research.md`

## `sources/llvm-project/llvm/lib/Transforms/Scalar/LoopInterchange.cpp`
Purpose: legality/profitability/transform pipeline for interchanging tightly nested loops to improve memory locality and sometimes vectorization.

Important symbols/configuration:
- Main driver types: `LoopInterchange`, `LoopInterchangeLegality`, `LoopInterchangeProfitability`, `LoopInterchangeTransform`, `CacheCostManager`.
- Tunables: `loop-interchange-threshold`, `loop-interchange-max-mem-instr-ratio`, min/max nest depth, ordered `loop-interchange-profitabilities`, and `loop-interchange-reduction-to-mem`.
- `LoopsInterchanged` counts successful swaps.
- Dependence representation is `CharMatrix`, where each row is a direction vector plus a final forward/non-forward marker.

Dependencies/integration:
- Legality depends on `DependenceInfo`, `ScalarEvolution`, `LoopInfo`, `DominatorTree`, and loop-nest structure.
- Profitability can use cache analysis (`CacheCost`), a legacy instruction-order heuristic, and a vectorization-oriented dependence test.
- Transformation updates CFG, `LoopInfo`, dominators, LCSSA, and forgets affected loops in `ScalarEvolution`.
- Emits analysis/missed/success remarks through `OptimizationRemarkEmitter`.

Key implementation roles:
- `populateDependencyMatrix` computes pairwise memory dependences over simple loads/stores and rejects too-expensive cases by the mem-instr ratio guard.
- `isLegalToInterChangeLoops` checks lexicographic positivity of dependence vectors after swapping columns.
- `currentLimitations`, `tightlyNested`, and multiple PHI/LCSSA helpers encode the supported loop-shape subset.
- `transform` rewires branches/preheaders/latches, restructures loop hierarchy, handles LCSSA PHIs, and may lower an inner reduction to memory to preserve semantics.

Risks:
- The transform is shape-sensitive: unique exits, latch-as-exiting-block, tightly nested single-subloop chains, supported induction/reduction PHIs, and restricted call/memory behavior.
- Dependence precision is intentionally coarse in places (`*`, `I`, forward summary marker), so legality is conservative and compile-time bound by O(mem²).
- Interchangeing reductions can invalidate nowrap/ninf assumptions; the pass explicitly drops those flags after transform.
- PHI/LCSSA motion is the hardest correctness area, especially for multi-level nests and exit/latch corner cases.

Study notes:
- The file is easiest to follow as three stages: build dependence matrix, decide profitability, then rewire CFG/loop metadata.
- The profitability stack is ordered and short-circuits; default behavior prefers instruction-order cost then vectorization unless CLI changes it.
- `reduction2Memory`, `moveLCSSAPhis`, and `adjustLoopBranches` are the most transformation-heavy routines and worth reading with a CFG sketch.
