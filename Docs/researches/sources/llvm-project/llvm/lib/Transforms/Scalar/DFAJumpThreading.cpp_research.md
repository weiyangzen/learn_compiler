# Research: sources/llvm-project/llvm/lib/Transforms/Scalar/DFAJumpThreading.cpp

Source group: `group-006671-47c7effb09c5`
Grouped report: `Docs/researches/groups/group-006671-47c7effb09c5_research.md`

## `sources/llvm-project/llvm/lib/Transforms/Scalar/DFAJumpThreading.cpp`
Purpose: loop-local jump-threading pass for predictable DFA-style `switch` state machines. It clones blocks along enumerated state-transition paths so cloned switch blocks can branch directly to the next case.

Important symbols/configuration:
- Hidden knobs: `EarlyExitHeuristic`, `MaxPathLength`, `MaxNumVisitiedPaths`, `MaxNumPaths`, `CostThreshold`, `MaxClonedRate`, `MaxOuterUseBlocks`, and `ClViewCfgBefore`.
- `SelectInstToUnfold` and `DFAJumpThreading::unfold()` convert eligible single-use selects into CFG before threading; this broadens candidate recognition.
- `MainSwitch` performs use-def traversal from switch condition PHIs/selects/constants to decide predictability and collect unfoldable selects.
- `AllSwitchPaths` builds `ThreadingPath`s by walking PHI-defined state transitions and CFG paths within the outer loop, then unifies equivalent exit states by switch destination.
- `TransformDFA` does legality/profitability checks with `CodeMetrics`, clones/reuses blocks keyed by `(BB, state)`, updates predecessor/successor PHIs, restores SSA with `SSAUpdaterBulk`, and rewrites cloned switch terminators to unconditional branches.

Dependencies:
- Requires `AssumptionCache`, `DomTreeUpdater`, `LoopInfo`, `TargetTransformInfo`, `OptimizationRemarkEmitter`, cloning/value-mapping helpers, and `CodeMetrics`.
- Uses domtree updates throughout and optionally verifies the function under `EXPENSIVE_CHECKS`.

Integration role:
- Operates on one switch opportunity per function currently, because CFG/LoopInfo interaction is still conservative.
- Integrates with new PM via `DFAJumpThreadingPass::run`; preserves domtree and preserves loop analysis only if not broken.
- Emits optimization remarks for missed profitability/legality cases and successful threading.

Risks:
- Path enumeration can explode; the pass mitigates with multiple hard limits and an early-exit heuristic for same-loop unpredictable inputs.
- Correctness depends on PHI repair, SSA restoration, and clone reuse by state; subtle bugs here can create malformed CFG/SSA.
- Profitability is heuristic and code-size sensitive; cloned-rate and outer-use-block caps try to avoid downstream compile-time/perf regressions.
- Candidate detection is intentionally narrow: switch condition must trace back through PHIs/selects/constants in-loop, and select unfolding has structural constraints.

Study notes:
- Read in order: `MainSwitch::isCandidate()`, `AllSwitchPaths::findTPaths()/unifyTPaths()`, then `TransformDFA`.
- The most important design idea is the state-specific clone cache (`DuplicateBlockMap`): same original block may be reused for multiple threaded paths if the exit state matches.
- This pass is more CFG-structural than the other files here; understanding its PHI and domtree maintenance is more important than individual IR pattern matching.
