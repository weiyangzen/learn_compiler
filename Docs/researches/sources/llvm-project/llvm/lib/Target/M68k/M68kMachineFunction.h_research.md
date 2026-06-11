# Research: sources/llvm-project/llvm/lib/Target/M68k/M68kMachineFunction.h

Source group: `group-006527-57b10bcf341c`
Grouped report: `Docs/researches/groups/group-006527-57b10bcf341c_research.md`

## `sources/llvm-project/llvm/lib/Target/M68k/M68kMachineFunction.h`
Defines M68k-specific `MachineFunctionInfo` state for frame layout, tail calls, PIC, varargs, musttail forwarding, and calling-convention bookkeeping. Important fields are `RestoreBasePointerOffset`, `CalleeSavedFrameSize`, `BytesToPopOnReturn`, `ReturnAddrIndex`, `TailCallReturnAddrDelta`, `GlobalBaseReg`, `VarArgsFrameIndex`, `HasPushSequences`, `SRetReturnReg`, `ForwardedMustTailRegParms`, and `ArgumentStackSize`. Integration role is as shared mutable state across lowering/frame/call passes; risk comes from sparse implementation in this subset (`setRestoreBasePointer` is declared but not shown), so some invariants must be verified elsewhere.
