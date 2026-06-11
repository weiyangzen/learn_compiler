# Research: sources/llvm-project/llvm/lib/Transforms/Scalar/ADCE.cpp

Source group: `group-006670-1527e9e33654`
Grouped report: `Docs/researches/groups/group-006670-1527e9e33654_research.md`

## `sources/llvm-project/llvm/lib/Transforms/Scalar/ADCE.cpp`
- Purpose: implements Aggressive Dead Code Elimination, starting from an optimistic assumption that instructions are dead until proven live.
- Important symbols/configuration: hidden flags `adce-remove-control-flow` and `adce-remove-loops`; `BlockInfoType` tracks block liveness, live PHIs, control-flow liveness, and reverse-postorder index; `ADCEChanged` reports control-flow vs non-debug changes.
- Core algorithm: `initialize()` seeds always-live roots, loop/backedge handling, and blocks with dead terminators; `markLiveInstructions()` propagates liveness backward and through PHI/control dependences using reverse IDF on the postdominator tree; `removeDeadInstructions()` drops dead instructions and dead debug records.
- CFG integration: `updateDeadRegions()` rewrites dead conditional/switch terminators to unconditional branches toward a “preferred” live successor, then updates dominator/postdominator trees through `DomTreeUpdater`.
- Dependencies: heavy use of `PostDominatorTree`, optional `DominatorTree`, reverse IDF, debug-info APIs, and `MemorySSA` preservation logic.
- Risks/study notes: behavior is sensitive to control-flow removal flags and infinite-loop treatment. The pass preserves debug-scope liveness carefully, but only limited assignment-tracking support is visible. CFG rewrites depend on postdom-based reachability assumptions.
