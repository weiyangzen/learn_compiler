# Research: sources/llvm-project/llvm/unittests/Target/SPIRV/SPIRVSortBlocksTests.cpp

Source group: `group-007265-df819e1f8606`
Grouped report: `Docs/researches/groups/group-007265-df819e1f8606_research.md`

## `sources/llvm-project/llvm/unittests/Target/SPIRV/SPIRVSortBlocksTests.cpp`
Purpose: validates `sortBlocks(*F)` on many CFG shapes, including reducible and irreducible cases, and whether a reorder was necessary. Important symbols are fixture `run`, `checkBasicBlockOrder`, and the boolean return from `sortBlocks`. Dependencies are the same SPIR-V utility/IR parsing stack as the partial-order tests. Integration role: this is the concrete consumer-facing behavior built atop ordering logic, likely preparing SPIR-V-valid block layout before emission. Risks/study notes: unlike `PartialOrderingVisitor`, irreducible graphs are accepted here with stable arbitrary order, so callers should understand the different failure models between ranking and sorting helpers.
