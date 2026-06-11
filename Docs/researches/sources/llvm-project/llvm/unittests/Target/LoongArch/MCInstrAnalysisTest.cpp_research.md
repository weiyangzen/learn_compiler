# Research: sources/llvm-project/llvm/unittests/Target/LoongArch/MCInstrAnalysisTest.cpp

Source group: `group-007265-df819e1f8606`
Grouped report: `Docs/researches/groups/group-007265-df819e1f8606_research.md`

## `sources/llvm-project/llvm/unittests/Target/LoongArch/MCInstrAnalysisTest.cpp`
Purpose: tests LoongArch `MCInstrAnalysis` instruction classification at MC layer for terminator/call/return/branch queries. Important symbols are parameterized `InstrAnalysisTest`, helper builders for `BEQ`, `B`, `BL`, and `JIRL`, and the `INSTANTIATE_TEST_SUITE_P` over `loongarch32` and `loongarch64`. Dependencies are target MC registration, `MCInstrInfo`, `MCInstrAnalysis`, and LoongArch opcode enums from `LoongArchMCTargetDesc.h`. Integration role: verifies semantics used by disassembly, CFG recovery, and tooling operating below MachineInstr level. Risk/study note: `JIRL` classification depends on destination/source register conventions, so ABI or opcode semantic changes would show up here first.
