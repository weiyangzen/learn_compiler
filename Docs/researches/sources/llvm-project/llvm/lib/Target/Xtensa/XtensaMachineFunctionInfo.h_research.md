# Research: sources/llvm-project/llvm/lib/Target/Xtensa/XtensaMachineFunctionInfo.h

Source group: `group-006638-de478572a993`
Grouped report: `Docs/researches/groups/group-006638-de478572a993_research.md`

## `sources/llvm-project/llvm/lib/Target/Xtensa/XtensaMachineFunctionInfo.h`
- Purpose: per-`MachineFunction` storage for Xtensa backend state not represented generically.
- Important fields: `BranchRelaxationScratchFrameIndex`, varargs metadata (`VarArgsFirstGPR`, `VarArgsOnStackFrameIndex`, `VarArgsInRegsFrameIndex`), `SaveFrameRegister`, and monotonically increasing `CPLabelId`.
- Dependencies: `MachineFunctionInfo`, `MachineFrameInfo`, target machine headers.
- Integration role: shared scratchpad used by lowering, frame lowering, and branch relaxation/constant-pool generation.
- Risks: no `.cpp` logic, so invariants are implicit; incorrect initialization/order of setters can corrupt varargs handling or branch relaxation.
- Study notes: `createCPLabelId()` is the source of per-function constant-pool label IDs referenced throughout lowering and asm printing.
