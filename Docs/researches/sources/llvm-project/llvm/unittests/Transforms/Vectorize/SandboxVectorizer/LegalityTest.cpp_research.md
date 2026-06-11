# Research: sources/llvm-project/llvm/unittests/Transforms/Vectorize/SandboxVectorizer/LegalityTest.cpp

Source group: `group-007270-3fc14ead2d0d`
Grouped report: `Docs/researches/groups/group-007270-3fc14ead2d0d_research.md`

## `sources/llvm-project/llvm/unittests/Transforms/Vectorize/SandboxVectorizer/LegalityTest.cpp`
Purpose: tests `LegalityAnalysis` decisions for sandbox vectorization, both with scheduling skipped and with dependency-aware scheduling enabled. Important symbols include `LegalityAnalysis::canVectorize`, result types `Widen` and `Pack`, `ResultReason` enums (`DiffOpcodes`, `DiffTypes`, `DiffMathFlags`, `DiffWrapFlags`, `NotConsecutive`, `CantSchedule`, `Unimplemented`, etc.), and helper types `CollectDescr` and `ShuffleMask`. Dependencies combine SandboxIR, AA, SE, TLI, dominators, and `InstrMaps`. Integration role is front-door filtering for vectorizer candidates; risks/study notes: this file is effectively the policy table for what mismatches currently block widening, and it shows that scheduling conflicts are modeled separately from type/opcode/form compatibility.
