# Research: sources/llvm-project/llvm/lib/Transforms/Utils/LoopPeel.cpp

Source group: `group-006691-e40f144b23d7`
Grouped report: `Docs/researches/groups/group-006691-e40f144b23d7_research.md`

## `sources/llvm-project/llvm/lib/Transforms/Utils/LoopPeel.cpp`

- Purpose: computes profitable peel counts and performs loop peeling by cloning iterations either from the front or, in a constrained case, the last iteration.
- Important symbols/config:
  - Stats/options: `NumPeeled`, `NumPeeledEnd`, `UnrollPeelCount`, `UnrollAllowPeeling`, `UnrollAllowLoopNestsPeeling`, `UnrollPeelMaxCount`, `UnrollForcePeelCount`, `DisableAdvancedPeeling`, `EnablePeelingForIV`, `PeeledCountMetaData`.
  - Legality/profitability entry points: `canPeel`, `canPeelLastIteration`, `computePeelCount`, `gatherPeelingPreferences`.
  - Heuristics:
    - `PhiAnalyzer` estimates iterations needed for header PHIs to become loop-invariant or induction-like after peeling.
    - `peelToTurnInvariantLoadsDereferenceable` looks for invariant loads that become safe/dereferenceable after peeling the first iteration.
    - `countToEliminateCompares` and `shouldPeelLastIteration` use SCEV to eliminate compare/select/minmax conditions by making early or final iterations constant-foldable.
    - `violatesLegacyMultiExitLoopCheck` preserves historical profile-based peeling conservatism.
  - Transformation core: `cloneLoopBlocks` and `peelLoop`.
- Dependencies/integration:
  - Uses `LoopInfo`, `LoopBlocksDFS`, `ScalarEvolution` and SCEV pattern matching, `TargetTransformInfo`, `AssumptionCache`, `DominatorTree`, cloning/remapping utilities, LoopSimplify, and loop/profile metadata helpers.
  - Integrates with noalias metadata cloning (`identifyNoAliasScopesToClone`, `cloneAndAdaptNoAliasScopes`) and loop estimated trip count metadata maintenance.
- Risks:
  - Profitability is heuristic-heavy and gated by code-size threshold, prior peeled count, target prefs, profile/trip-count availability, and special cases like unreachable/deopt exits.
  - `peelLoop` mutates CFG, LoopInfo, DT, SE, LCSSA, loop metadata, and branch/trip-count metadata; incorrect sequencing would corrupt multiple analyses.
  - Last-iteration peeling is deliberately narrow: single peeled iteration only, latch exit only, specific step-1 equality form.
  - Advanced peeling can be disabled for convergent-target concerns; `canPeel` changes behavior substantially under `DisableAdvancedPeeling`.
- Study notes:
  - Read `computePeelCount` before `peelLoop`; most policy lives there.
  - `PhiAnalyzer` is local and intentionally lightweight compared with full SCEV IV analysis; it is useful for understanding “peel to simplify PHIs” rather than generic induction discovery.
  - `cloneLoopBlocks` shows the implementation pattern LLVM uses for peeled iterations: clone RPO blocks, remap, resolve header PHIs statically per peeled iteration, patch exit PHIs/LCSSA, and then simplify the resulting loop again.
