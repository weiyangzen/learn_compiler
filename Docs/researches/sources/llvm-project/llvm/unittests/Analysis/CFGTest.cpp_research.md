# Research: sources/llvm-project/llvm/unittests/Analysis/CFGTest.cpp

Source group: `group-007225-671dfd36edd9`
Grouped report: `Docs/researches/groups/group-007225-671dfd36edd9_research.md`

## `sources/llvm-project/llvm/unittests/Analysis/CFGTest.cpp`
Provides a reusable fixture for `isPotentiallyReachable` and then checks many CFG shapes: same-block orderings, straight-line flow, loops, nested loops, unreachable regions, exclusion sets, and CFG mutation. Important symbols are `IsPotentiallyReachableTest::ParseAssembly`, `ExpectPath`, the local legacy `FunctionPass` that reruns the query with combinations of `DominatorTree`, `LoopInfo`, and `CycleInfo`, and the `ExclusionSet` populated from blocks named `excluded*`. Dependencies include `Analysis/CFG.h`, `CycleAnalysis`, `LoopInfo`, `DominatorTree`, IR parsing, legacy PM setup/init, and gtest; integration role is to verify the reachability utility remains correct regardless of which auxiliary analyses are available. Risks include wrong same-block ordering answers, missed loop backedge reachability, incorrect handling of unreachable-from-entry but internally connected regions, and stale results after CFG mutation or exclusion filtering; study note: this file doubles as a behavior spec for what “potentially reachable” means in partially unreachable CFGs.
