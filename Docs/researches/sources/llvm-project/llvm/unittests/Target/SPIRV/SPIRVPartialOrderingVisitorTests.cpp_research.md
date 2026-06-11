# Research: sources/llvm-project/llvm/unittests/Target/SPIRV/SPIRVPartialOrderingVisitorTests.cpp

Source group: `group-007265-df819e1f8606`
Grouped report: `Docs/researches/groups/group-007265-df819e1f8606_research.md`

## `sources/llvm-project/llvm/unittests/Target/SPIRV/SPIRVPartialOrderingVisitorTests.cpp`
Purpose: checks `PartialOrderingVisitor` rank assignment and traversal order over reducible SPIR-V CFG shapes. Important symbols are fixture `run`, `checkBasicBlockRank`, `Visitor->partialOrderVisit`, `Visitor->GetNodeRank`, and the death test for irreducible graphs. Dependencies are `SPIRVUtils.h`, asm parsing, and gtest/gmock. Integration role: verifies a deterministic partial order abstraction used by later block-sorting or structurization utilities. Risks/study notes: equal-rank cases deliberately permit ties but demand stable ordering; irreducible CFGs are expected to hard-fail rather than degrade gracefully.
