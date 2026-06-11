# Research: sources/llvm-project/llvm/test/MC/ARM/thumb1-relax-br.s

Source group: `group-006910-b747c5ce598d`
Grouped report: `Docs/researches/groups/group-006910-b747c5ce598d_research.md`

## `sources/llvm-project/llvm/test/MC/ARM/thumb1-relax-br.s`
Purpose: similar to the previous file but for unconditional `b`. Mach-O lacks a representable Thumb1 relocation and must reject, while Mach-O/ELF after relaxation use wide `b.w` with `ARM_THUMB_RELOC_BR22` or `R_ARM_THM_JUMP24`. Study note: the inline FIXME shows ELF support was considered separately from Mach-O limitations.
