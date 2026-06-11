# Research: sources/llvm-project/llvm/lib/Target/SPIRV/SPIRVTypeInst.cpp

Source group: `group-006585-93e6c6d16243`
Grouped report: `Docs/researches/groups/group-006585-93e6c6d16243_research.md`

## `sources/llvm-project/llvm/lib/Target/SPIRV/SPIRVTypeInst.cpp`
Purpose: implementation of the `SPIRVTypeInst` wrapper around MIR instructions representing SPIR-V type definitions.

Important symbols/configuration: `definesATypeRegister()` checks that operand 0 belongs to `SPIRV::TYPERegClass`; the constructor asserts this invariant for any non-null wrapped instruction. `isTypeIntN()` recognizes `OpTypeInt` and optionally checks bit width via operand 1, while `isAnyTypeFloat()` recognizes `OpTypeFloat`.

Dependencies/integration role: it relies on `MachineInstr`, `MachineRegisterInfo`, and SPIR-V opcode/regclass definitions. The wrapper is a small safety layer used by registry/utilities that track MIR-level SPIR-V types.

Risks/study notes: the validation is intentionally shallow: it only checks result regclass and opcode/operand position assumptions. Any malformed-but-type-classed instruction will still satisfy the wrapper.
