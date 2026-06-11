# Research: sources/llvm-project/llvm/lib/Target/RISCV/RISCVConstantPoolValue.h

Source group: `group-006562-c820228d75a7`
Grouped report: `Docs/researches/groups/group-006562-c820228d75a7_research.md`

## `sources/llvm-project/llvm/lib/Target/RISCV/RISCVConstantPoolValue.h`
- Purpose: declaration of the RISC-V constant-pool value class used by the backend.
- Important symbols: `RISCVConstantPoolValue`, `RISCVCPKind`, `Create`, `isGlobalValue`, `isExtSymbol`, `getExistingMachineCPValue`, `addSelectionDAGCSEId`, `print`, `equals`.
- Dependencies: `MachineConstantPoolValue`, `StringRef`, casting/error utilities, forward declarations for `GlobalValue` and `LLVMContext`.
- Integration role: public type boundary for target code that needs to create or inspect RISC-V constant-pool entries.
- Risks: the representation is a tagged union by convention (`GV` plus `StringRef S` with `Kind`), so misuse depends on callers respecting `Kind`.
- Study notes: there is no explicit ownership of external symbol storage beyond `StringRef`; caller/lifetime assumptions matter.
