# Research: sources/llvm-project/llvm/test/MC/X86/data-prefix32.s

Source group: `group-006983-39f8604b52ff`
Grouped report: `Docs/researches/groups/group-006983-39f8604b52ff_research.md`

## `sources/llvm-project/llvm/test/MC/X86/data-prefix32.s`
Purpose: positive 32-bit-mode check that `data16` emits `0x66` and selects `lgdtw`. Important symbols/config: disassembly expectations for both prefixed instruction and bare prefix directive. Integration role: tests assembler/disassembler agreement for explicit operand-size override in i386 mode; risk/study note: narrow regression target.
