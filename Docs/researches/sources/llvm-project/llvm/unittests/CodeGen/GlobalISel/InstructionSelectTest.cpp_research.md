# Research: sources/llvm-project/llvm/unittests/CodeGen/GlobalISel/InstructionSelectTest.cpp

Source group: `group-007232-0bcfedf41c11`
Grouped report: `Docs/researches/groups/group-007232-0bcfedf41c11_research.md`

## `sources/llvm-project/llvm/unittests/CodeGen/GlobalISel/InstructionSelectTest.cpp`
- Purpose: regression test for `InstructionSelect` iteration stability when the selector erases earlier, later, and current instructions during selection.
- Key symbols: `EraseMockInstructionSelector` tracks `NumSelected`, stores raw `MachineInstr*` snapshots, and erases instructions in a specific sequence inside `select()`; `TestInstructionSelectErase` injects it into `InstructionSelect` and expects exactly three selections.
- Dependencies/integration/risks/study notes: this is about pass walker robustness, not real pattern selection. The test is intentionally pointer- and ordering-sensitive, so it documents iterator invalidation expectations in `selectMachineFunction()`.
