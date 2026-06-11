# Research: sources/llvm-project/llvm/unittests/Analysis/DDGTest.cpp

Source group: `group-007226-df25b03a6d9c`
Grouped report: `Docs/researches/groups/group-007226-df25b03a6d9c_research.md`

## `sources/llvm-project/llvm/unittests/Analysis/DDGTest.cpp`
Purpose: unit tests for `DataDependenceGraph` construction and edge normalization.

- Important symbols: helper `runTest`, `DataDependenceGraph`, `DDGNode`, `DDGEdge`, `PiBlockDDGNode`, `findEdgesTo`, `getDependencies`.
- Dependencies: `AliasAnalysis`, `AssumptionCache`, `BasicAliasAnalysis`, `LoopInfo`, `ScalarEvolution`, `DependenceInfo`, `TargetLibraryInfo`; tests build full loop-analysis context manually.
- Integration role: first test validates recovered loop-carried anti-dependence distance information; second verifies pi-block formation deduplicates parallel edges of the same kind/direction.
- Risks: these tests are highly coupled to exact loop structure and dependence classification. Small changes in dependence reasoning, pi-block formation, or memory-edge canonicalization can shift counts.
- Study notes: the pi-block test is useful when studying DDG compression rules: memory and def-use duplicates should collapse when nodes are grouped into a pi-block.
