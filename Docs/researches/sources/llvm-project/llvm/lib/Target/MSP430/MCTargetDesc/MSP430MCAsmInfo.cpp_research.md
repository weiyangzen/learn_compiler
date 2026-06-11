# Research: sources/llvm-project/llvm/lib/Target/MSP430/MCTargetDesc/MSP430MCAsmInfo.cpp

Source group: `group-006528-0de8d2524187`
Grouped report: `Docs/researches/groups/group-006528-0de8d2524187_research.md`

## `sources/llvm-project/llvm/lib/Target/MSP430/MCTargetDesc/MSP430MCAsmInfo.cpp`
Purpose: initializes MSP430 MC assembly/ELF properties. Key settings are `CodePointerSize = 4` for DWARF despite 16-bit code pointers, `CalleeSaveStackSlotSize = 2`, `CommentString = ";"`, `SeparatorString = "{"`, ELF BSS/directive flags, and `ExceptionsType = DwarfCFI`; this feeds asm/object/debug emission, with the main risk being debug/unwind assumptions diverging from the physical pointer size.
