# Research: sources/llvm-project/llvm/test/MC/X86/data-prefix16.s

Source group: `group-006983-39f8604b52ff`
Grouped report: `Docs/researches/groups/group-006983-39f8604b52ff_research.md`

## `sources/llvm-project/llvm/test/MC/X86/data-prefix16.s`
Purpose: positive 16-bit-mode check that `data32` emits `0x66` and changes `lgdt` width. Important symbols/config: object/disassembly pipeline and a standalone `data32` line. Integration role: complements the failure test by confirming legal prefix emission in code16 mode; risk/study note: minimal but precise.
