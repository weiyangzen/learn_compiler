# Research: sources/llvm-project/llvm/lib/Target/MSP430/MCTargetDesc/MSP430FixupKinds.h

Source group: `group-006527-57b10bcf341c`
Grouped report: `Docs/researches/groups/group-006527-57b10bcf341c_research.md`

## `sources/llvm-project/llvm/lib/Target/MSP430/MCTargetDesc/MSP430FixupKinds.h`
Enumerates MSP430-specific fixup kinds and documents that their order must match backend metadata tables. The set covers absolute, PC-relative, byte-oriented, relaxable, and symbol-difference relocations. High coupling to `MSP430AsmBackend.cpp`/ELF writer means ordering mistakes are particularly dangerous.
