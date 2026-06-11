# Research: sources/llvm-project/llvm/unittests/Target/ARM/MachineInstrTest.cpp

Source group: `group-007264-958a6cbc09a4`
Grouped report: `Docs/researches/groups/group-007264-958a6cbc09a4_research.md`

## `sources/llvm-project/llvm/unittests/Target/ARM/MachineInstrTest.cpp`
- Purpose: large property test suite over ARM MVE/VFP instruction metadata flags in MC descriptors.
- Important symbols/config: local classifier lambdas enumerate expected opcodes for `DoubleWidthResult`, `HorizontalReduction`, `RetainsPreviousHalfElement`, `ValidForTailPredication`, side-effect expectations, and `VecSize` encoding.
- Dependencies/integration: uses `ARMSubtarget`, `MCInstrInfo`, `ARMII::TSFlags`, and the generated opcode set up to `ARM::INSTRUCTION_LIST_END`.
- Risks/study notes: this is a manual oracle over many opcodes, so it is brittle but high-value; it catches tablegen flag drift affecting tail-predication safety, side-effect modeling, and vector-size semantics.
