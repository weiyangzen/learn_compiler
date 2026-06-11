# Research: sources/llvm-project/llvm/unittests/CodeGen/RematerializerTest.cpp

Source group: `group-007235-8d000ba7e683`
Grouped report: `Docs/researches/groups/group-007235-8d000ba7e683_research.md`

## `sources/llvm-project/llvm/unittests/CodeGen/RematerializerTest.cpp`
- Purpose: extensive behavioral coverage for `Rematerializer`, including dependency ordering, region partitioning, reuse, user transfer, live-interval updates, subregister handling, and rollback.
- Important symbols/config: `RematerializerTest` derives from `CodeGenTestBase`; `parseMIRAndInit()` parses MIR, builds rematerialization regions from basic-block and terminator boundaries, initializes `LiveIntervals`, runs `Rematerializer::analyze()`, and exposes helpers/macros like `EXPECT_REMAT` and `ASSERT_REGION_SIZES`.
- Dependencies: `Rematerializer`, `LiveIntervalsAnalysis`, `RegisterPressure`, MIR snippets targeting AMDGPU (`amdgcn--`, `gfx950`), and `Rollbacker` listener support.
- Integration role: this is effectively a specification suite for region-based rematerialization APIs (`rematerializeToRegion`, `rematerializeToPos`, `transferUser`, `transferRegionUsers`, `updateLiveIntervals`, rollback listeners).
- Risks: highly stateful tests depend on exact region construction and register indexing order; small analysis changes can cascade through size/user-count expectations. MIR snippets also encode target-specific rematerializability assumptions.
- Study notes: the most instructive cases are `TreeRematRollback`, `MultiplePathsRematOrder`, `SplitSubRegDeadDef`, and the rollback tests; together they show the invariants around origin tracking, dependency ordering, and safe LIS repair.
