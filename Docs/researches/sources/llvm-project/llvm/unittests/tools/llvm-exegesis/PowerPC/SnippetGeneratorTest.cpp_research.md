# Research: sources/llvm-project/llvm/unittests/tools/llvm-exegesis/PowerPC/SnippetGeneratorTest.cpp

Source group: `group-007272-7beead384e4c`
Grouped report: `Docs/researches/groups/group-007272-7beead384e4c_research.md`

## `sources/llvm-project/llvm/unittests/tools/llvm-exegesis/PowerPC/SnippetGeneratorTest.cpp`
- Mirrors Mips/RISCV snippet-generator coverage for PowerPC, including explicit-reg serialization, tied-register serialization, and parallel memory-use cases.
- Important symbols: `ExecutionMode::SERIAL_VIA_EXPLICIT_REGS`, `ALWAYS_SERIAL_TIED_REGS_ALIAS`, and `ParallelSnippetGenerator::kMinNumDifferentAddresses`.
- Study note: tests are backend-structure aware but still template-level, checking operand assignment choices like `X1` and `X13` for memory forms.
