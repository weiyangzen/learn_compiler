# Research: sources/llvm-project/llvm/unittests/Transforms/Vectorize/SandboxVectorizer/SeedCollectorTest.cpp

Source group: `group-007271-5f24d0aaefa7`
Grouped report: `Docs/researches/groups/group-007271-5f24d0aaefa7_research.md`

## `sources/llvm-project/llvm/unittests/Transforms/Vectorize/SandboxVectorizer/SeedCollectorTest.cpp`
- Purpose: validates `SeedBundle`, memory-specialized bundles (`StoreSeedBundle`, `LoadSeedBundle`), `SeedContainer`, and `SeedCollector`; builds real `ScalarEvolution`/`LoopInfo` state and uses `SeedBundleForTest` to expose the abstract base behavior.
- Coverage/integration: checks used-lane bookkeeping, slicing by bit budget, memory-order insertion via SCEV, bundle grouping of consecutive/gapped/vector/mixed-type loads/stores, optional `AllowDiffTypes`, iterator skipping of fully-used bundles, and erase callbacks when seeds are removed; notable risks are dependence on exact memory-order reasoning and an acknowledged iterator/range-size mismatch around used bundles.
