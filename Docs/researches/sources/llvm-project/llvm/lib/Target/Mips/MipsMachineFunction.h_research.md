# Research: sources/llvm-project/llvm/lib/Target/Mips/MipsMachineFunction.h

Source group: `group-006538-e953a2b77c8c`
Grouped report: `Docs/researches/groups/group-006538-e953a2b77c8c_research.md`

## `sources/llvm-project/llvm/lib/Target/Mips/MipsMachineFunction.h`
Declares `MipsFunctionInfo`, the per-function MIPS backend state carrier used by lowering, frame layout, and post-ISel helpers. Important fields are `GlobalBaseReg`, EH/ISR frame indices, `MoveF64ViaSpillFI`, `SaveS2`, and `StubsNeeded`; integration risk is that several scalar members and FI arrays have no in-class initializer in the visible header, so safe use depends on callers setting them before reads or on constructor/default-type behavior outside what is obvious here.
