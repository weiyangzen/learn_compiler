# Research: sources/llvm-project/llvm/test/MC/ARM/thumb1-relax-ldrlit.s

Source group: `group-006910-b747c5ce598d`
Grouped report: `Docs/researches/groups/group-006910-b747c5ce598d_research.md`

## `sources/llvm-project/llvm/test/MC/ARM/thumb1-relax-ldrlit.s`
Purpose: confirms literal `ldr r0, _func2` requiring relocation is unsupported for Mach-O Thumb1. Integration role is negative coverage for relocation creation, not literal pool encoding itself. Risk is minimal but diagnostic wording is exact.
