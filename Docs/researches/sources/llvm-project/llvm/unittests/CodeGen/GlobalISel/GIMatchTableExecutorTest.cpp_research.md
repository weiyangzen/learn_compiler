# Research: sources/llvm-project/llvm/unittests/CodeGen/GlobalISel/GIMatchTableExecutorTest.cpp

Source group: `group-007232-0bcfedf41c11`
Grouped report: `Docs/researches/groups/group-007232-0bcfedf41c11_research.md`

## `sources/llvm-project/llvm/unittests/CodeGen/GlobalISel/GIMatchTableExecutorTest.cpp`
- Purpose: verifies `GIMatchTableExecutor::fastDecodeULEB128`.
- Key symbols: macro `EXPECT_DECODE_ULEB128_EQ` checks both decoded value and consumed byte count; coverage includes 1-byte values, multi-byte values, large 64-bit values, and encodings with extra padding bytes.
- Dependencies/integration/risks: standalone algorithm test with no target setup; the interesting contract is that decoding stops at the first terminating byte even if the encoding is padded, which matters for match-table bytecode readers.
