# Research: sources/llvm-project/llvm/test/MC/X86/gotpcrel_norelax.s

Source group: `group-006983-39f8604b52ff`
Grouped report: `Docs/researches/groups/group-006983-39f8604b52ff_research.md`

## `sources/llvm-project/llvm/test/MC/X86/gotpcrel_norelax.s`
Purpose: verify `@GOTPCREL_NORELAX` always emits plain `R_X86_64_GOTPCREL` relocations. Important symbols/config: many arithmetic/test/move/call/jmp forms using `%rip`-relative GOT references across 32-bit, extended, and 64-bit registers. Integration role: tests the “do not relax” spelling reaches relocation lowering consistently across instruction classes; risk/study note: ABI-level behavior, not disassembly formatting.
