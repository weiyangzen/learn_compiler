# Research: sources/llvm-project/llvm/unittests/Target/VE/MachineInstrTest.cpp

Source group: `group-007265-df819e1f8606`
Grouped report: `Docs/researches/groups/group-007265-df819e1f8606_research.md`

## `sources/llvm-project/llvm/unittests/Target/VE/MachineInstrTest.cpp`
Purpose: exhaustively checks encoded VL-register operand index metadata (`GET_VLINDEX(Desc.TSFlags)`) for many VE opcodes. Important symbols are the large local `VLIndex` switch, target initialization and `TargetMachine`/`VESubtarget` creation, and the loop over `VE::INSTRUCTION_LIST_END` comparing expected values against `MCInstrDesc::TSFlags`. Dependencies are VE opcode enums, VE instr/subtarget/target-machine classes, and MC instruction info. Integration role: this is backend tablegen/descriptor validation for instruction format metadata used when interpreting vector-length operands. Risks/study notes: the manually curated switch is large and intentionally partial (`-2` skips unknown/default cases), so new opcodes or renamed formats require explicit test maintenance.
