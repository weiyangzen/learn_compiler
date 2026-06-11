# Research: sources/llvm-project/llvm/lib/Target/RISCV/RISCVConstantPoolValue.cpp

Source group: `group-006562-c820228d75a7`
Grouped report: `Docs/researches/groups/group-006562-c820228d75a7_research.md`

## `sources/llvm-project/llvm/lib/Target/RISCV/RISCVConstantPoolValue.cpp`
- Purpose: implements the RISC-V-specific `MachineConstantPoolValue` subtype for global-value and external-symbol constant-pool entries.
- Important symbols: constructors, `Create` factories, `getExistingMachineCPValue`, `addSelectionDAGCSEId`, `print`, `equals`.
- Dependencies: `MachineConstantPool`, `FoldingSetNodeID`, LLVM IR `Type`/`GlobalValue`, and string handling.
- Integration role: gives the backend a deduplicatable, printable, CSE-identifiable constant-pool object for target-specific pool entries.
- Risks: uniqueness/equality is only on `GV` pointer or symbol string; any future need for relocation mode / target flags / offset would require extending identity logic.
- Study notes: `getExistingMachineCPValue` performs a linear scan and checks alignment compatibility first, then `equals`. The ext-symbol constructor hardcodes `i64` type.
