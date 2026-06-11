# Research: sources/llvm-project/llvm/unittests/CodeGen/GlobalISel/ConstantFoldingTest.cpp

Source group: `group-007232-0bcfedf41c11`
Grouped report: `Docs/researches/groups/group-007232-0bcfedf41c11_research.md`

## `sources/llvm-project/llvm/unittests/CodeGen/GlobalISel/ConstantFoldingTest.cpp`
- Purpose: tests generic constant folding helpers and builder behavior in GlobalISel.
- Key symbols: `FoldWithBuilder` confirms `CSEMIRBuilder` and `buildInstr()` fold obvious constant arithmetic and `G_SEXT_INREG`; `FoldBinOp` directly probes `ConstantFoldBinOp` across many integer ops with integer and mixed int/float-bitpattern operands.
- Dependencies/integration/risks/study notes: relies on `mi_match`, `m_ICst`, and `MachineRegisterInfo`; mixed int/float cases show these folders work on underlying APInt payloads rather than type-safe arithmetic, which is a key study point when reading generic opcode folders.
