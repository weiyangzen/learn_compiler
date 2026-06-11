# Research: sources/llvm-project/llvm/test/MC/X86/fixup-cpu-mode.s

Source group: `group-006983-39f8604b52ff`
Grouped report: `Docs/researches/groups/group-006983-39f8604b52ff_research.md`

## `sources/llvm-project/llvm/test/MC/X86/fixup-cpu-mode.s`
Purpose: regression that symbol fixups remain correct even if the source switches to `.code32` after a 64-bit instruction. Important symbols/config: `sub $edata, %r12` before `.code32`, expecting disassembly `subq $0, %r12`. Integration role: tests fixup resolution independent of later parser mode changes; risk/study note: tiny file, but it guards cross-mode state leakage.
