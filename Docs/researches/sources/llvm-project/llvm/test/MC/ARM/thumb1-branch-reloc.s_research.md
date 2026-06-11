# Research: sources/llvm-project/llvm/test/MC/ARM/thumb1-branch-reloc.s

Source group: `group-006910-b747c5ce598d`
Grouped report: `Docs/researches/groups/group-006910-b747c5ce598d_research.md`

## `sources/llvm-project/llvm/test/MC/ARM/thumb1-branch-reloc.s`
Purpose: verifies relocation kinds for Thumb1 conditional and unconditional branches to externals and same-section globals. Important relocations are `R_ARM_THM_JUMP11` and `R_ARM_THM_JUMP8`, and the `.text.insection` case checks only the global target needs relocation. Study note: this distinguishes relocation emission from branch encoding width.
