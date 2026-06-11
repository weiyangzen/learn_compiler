# Research: sources/llvm-project/llvm/lib/Transforms/Scalar/DeadStoreElimination.cpp

Source group: `group-006672-98599e678f8f`
Grouped report: `Docs/researches/groups/group-006672-98599e678f8f_research.md`

## `sources/llvm-project/llvm/lib/Transforms/Scalar/DeadStoreElimination.cpp`
- Purpose: implements MemorySSA-backed dead store elimination plus related store cleanups: full dead-store removal, partial-overwrite shortening/merging, end-of-function dead writes, redundant stores of existing values, calloc folding, and condition-implied store elimination.
- Important symbols/config: `DSEState` is the core analysis/mutation object; `OverwriteResult` classifies overwrite relationships; `MemoryLocationWrapper`/`MemoryDefWrapper` normalize per-def write locations. Tunables include `dse-memoryssa-scanlimit`, `dse-memoryssa-walklimit`, `dse-memoryssa-partial-store-limit`, `dse-memoryssa-defs-per-block-limit`, `dse-optimize-memoryssa`, and flags for partial overwrite tracking/merging and initializes-attr handling. Stats/debug counters (`NumFastStores`, `NumRedundantStores`, `MemorySSACounter`) expose profitability and throttling.
- Dependencies: heavily tied to `MemorySSA`, `MemorySSAUpdater`, `AliasAnalysis`, `DominatorTree`, `PostDominatorTree`, `CycleInfo`, `TargetLibraryInfo`, `DataLayout`, capture/escape analysis, and debug info helpers. It also reasons about atomics, lifetime intrinsics, `free`, `malloc`/`calloc`, and `initializes` attributes.
- Integration role: this is the scalar DSE pass implementation for both new PM (`DSEPass::run`) and legacy PM (`DSELegacyPass`). It preserves CFG and MemorySSA when successful and mutates IR/MSSA in lockstep.
- Risks: correctness depends on conservative barriers around throws, atomics, loop-dependent aliasing, and post-dominance for visibility after return. Compile-time pressure is explicitly managed by multiple scan/path/step limits; behavior can change materially when those caps or `OptimizeMemorySSA` are toggled. Partial-overlap code is intricate and mixes IR mutation with debug-fragment repair.
- Study notes: trace `eliminateDeadStores()` first, then `DSEState::eliminateDeadDefs()` and `getDomMemoryDef()`. The file’s real complexity is not “delete prior store” but proving absence of intervening reads and visibility on all exits.
