# Research: sources/llvm-project/llvm/lib/Target/XCore/MCTargetDesc/XCoreMCAsmInfo.cpp

Source group: `group-006636-19a902a14fa4`
Grouped report: `Docs/researches/groups/group-006636-19a902a14fa4_research.md`

## `sources/llvm-project/llvm/lib/Target/XCore/MCTargetDesc/XCoreMCAsmInfo.cpp`
Defines XCore assembler syntax/properties via `XCoreMCAsmInfo`, derived from `MCAsmInfoELF`.

Configuration choices: supports DWARF CFI, 16/32-bit data directives (`.short`, `.long`), no 64-bit data directive, `.space` for zero fill, `#` comments, `.asciiz`, no ELF hidden/protected visibility attrs, `ExceptionHandling::DwarfCFI`, and `UseIntegratedAssembler = false`.

Integration role: tells generic MC/asm infrastructure how to print/objectify XCore assembly. Risk/study note: disabling the integrated assembler is a meaningful toolchain assumption; external assembler compatibility matters.
