# Research: sources/llvm-project/llvm/test/TableGen/Common/RegClassByHwModeCommon.td

Source group: `group-006989-4ad8a5d7d638`
Grouped report: `Docs/researches/groups/group-006989-4ad8a5d7d638_research.md`

## `sources/llvm-project/llvm/test/TableGen/Common/RegClassByHwModeCommon.td`
Purpose: common register and instruction scaffolding for hardware-mode-sensitive register-class tests. Key pieces are `MyReg`, `MyClass`, `XRegs`, `YRegs`, and `TestInstruction` with simple 16-bit encoding fields. Role: provides stable register-class definitions for downstream hwmode tests. Study note: this file itself does not define modes, only common classes/instructions.
