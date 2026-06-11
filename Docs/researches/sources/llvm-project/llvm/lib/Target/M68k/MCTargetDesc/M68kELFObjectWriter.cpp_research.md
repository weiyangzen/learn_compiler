# Research: sources/llvm-project/llvm/lib/Target/M68k/MCTargetDesc/M68kELFObjectWriter.cpp

Source group: `group-006527-57b10bcf341c`
Grouped report: `Docs/researches/groups/group-006527-57b10bcf341c_research.md`

## `sources/llvm-project/llvm/lib/Target/M68k/MCTargetDesc/M68kELFObjectWriter.cpp`
Maps MC fixups plus M68k symbol specifiers to ELF relocation types. `getType` currently recognizes only generic data fixups (`FK_Data_1/2/4`), then `getRelocType` selects TLS, GOT/GOTOFF/GOTPCREL, PLT, PC-relative, or absolute relocations and marks TLS symbols with `STT_TLS`. Integration is straightforward with `M68kMCInstLower`/`M68kMCCodeEmitter`; risk is explicit incompleteness (`llvm_unreachable("Unimplemented")`) for unsupported fixup/specifier combinations.
