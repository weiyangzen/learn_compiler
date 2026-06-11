# Research: sources/llvm-project/llvm/lib/Transforms/Vectorize/SandboxVectorizer/Passes/SeedCollection.cpp

Source group: `group-006699-2d1d9ebd02ee`
Grouped report: `Docs/researches/groups/group-006699-2d1d9ebd02ee_research.md`

## `sources/llvm-project/llvm/lib/Transforms/Vectorize/SandboxVectorizer/Passes/SeedCollection.cpp`
- Purpose: collects vectorization seed slices from load/store groups and runs a region-pass pipeline on each candidate slice.
- Important symbols: CLI knobs `sbvec-vec-reg-bits`, `sbvec-allow-non-pow2`, `sbvec-collect-seeds`; constructor validates optional aux arg `DiffTypesArgStr`; `runOnFunction` iterates store seed bundles, computes element width/address space/target vector register width, tries largest slices first, and invokes region passes on each non-empty slice.
- Dependencies/configuration: depends on `SeedCollector`, `VecUtils`, `TargetTransformInfo::getLoadStoreVecRegBitWidth`, `ScalarEvolution`, `DataLayout`, and the region pass builder.
- Integration role: entry point of the default pipeline; it defines candidate seed regions that downstream passes try to vectorize transactionally.
- Risks/study notes: visible code only iterates `SC.getStoreSeeds()`, so load-seed collection may be for other flows or omitted here; slice search can be expensive, hence the progressive halving and used-bit tracking.
