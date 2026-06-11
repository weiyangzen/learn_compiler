# Research: sources/llvm-project/llvm/test/MC/Sparc/sparc-atomic-instructions.s

Source group: `group-006943-74769fb4e9bb`
Grouped report: `Docs/researches/groups/group-006943-74769fb4e9bb_research.md`

## `sources/llvm-project/llvm/test/MC/Sparc/sparc-atomic-instructions.s`
Purpose: atomic/memory-barrier coverage for `stbar`, `swap[a]`, and `ldstub[a]`. The same encodings are checked on V8 and V9, while V9 disassembly prefers named ASIs like `#ASI_SNF`; integration role is both opcode encoding and arch-dependent pretty-printing.
