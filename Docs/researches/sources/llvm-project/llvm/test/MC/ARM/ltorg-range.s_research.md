# Research: sources/llvm-project/llvm/test/MC/ARM/ltorg-range.s

Source group: `group-006906-f959a5f3b217`
Grouped report: `Docs/researches/groups/group-006906-f959a5f3b217_research.md`

## `sources/llvm-project/llvm/test/MC/ARM/ltorg-range.s`
Purpose: checks `.ltorg` placement preserves in-range literal loads across repeated pool dumps and long `.rep` gaps. Important symbols are repeated `ldr r0, =0x01020304`, two explicit `.ltorg`s, and `.rep 1028` word padding. Integration role is range-sensitive literal pool scheduling; study note: this uses disassembly to prove both code and literal presence.
