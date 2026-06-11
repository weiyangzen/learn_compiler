# Research: sources/llvm-project/llvm/lib/Transforms/Vectorize/SandboxVectorizer/SeedCollector.cpp

Source group: `group-006699-2d1d9ebd02ee`
Grouped report: `Docs/researches/groups/group-006699-2d1d9ebd02ee_research.md`

## `sources/llvm-project/llvm/lib/Transforms/Vectorize/SandboxVectorizer/SeedCollector.cpp`
- Purpose: collects grouped load/store “seed bundles” from a basic block for later vectorization attempts.
- Important symbols: compile-time caps `sbvec-seed-bundle-size-limit` and `sbvec-seed-groups-limit`; `SeedBundle::getSlice` finds a contiguous unused slice within a max bit budget and optionally enforces power-of-two total width; `SeedContainer::getKey` groups by base pointer, type-or-null, and opcode; `SeedCollector` registers an erase callback so deleted instructions are marked used.
- Dependencies/configuration: uses `ScalarEvolution`, `LoopAccessAnalysis`-related memory-base helpers, SandboxIR `Utils`, and LLVM type legality checks; `AllowDiffTypes` changes bundle keying by nulling the type component.
- Integration role: pre-pass discovery mechanism feeding `SeedCollection`.
- Risks/study notes: only simple loads/stores with vectorizable element types are accepted; scalable vectors and architecturally awkward FP types are excluded; used-seed handling is important because vectorization may erase original instructions while the collector still exists.
