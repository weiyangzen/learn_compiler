# Research: sources/llvm-project/llvm/lib/Target/XCore/XCoreRegisterInfo.td

Source group: `group-006637-3203cf84a21b`
Grouped report: `Docs/researches/groups/group-006637-3203cf84a21b_research.md`

## `sources/llvm-project/llvm/lib/Target/XCore/XCoreRegisterInfo.td`
Defines the XCore register file for TableGen. It declares the 16 architectural registers with DWARF numbers, then two register classes: allocatable `GRRegs` (R0-R11 excluding CP/DP/SP/LR) and non-allocatable `RRegs` including reserved registers. This file feeds generated register enums/descriptors used by instruction selection, register allocation, asm/disasm, and debug info. Study note: `R10` is in `GRRegs`, so its frame-pointer reservation is a dynamic policy decision made in C++, not a static class exclusion.
