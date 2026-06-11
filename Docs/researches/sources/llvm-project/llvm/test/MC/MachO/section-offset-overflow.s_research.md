# Research: sources/llvm-project/llvm/test/MC/MachO/section-offset-overflow.s

Source group: `group-006918-8120d75fa46c`
Grouped report: `Docs/researches/groups/group-006918-8120d75fa46c_research.md`

## `sources/llvm-project/llvm/test/MC/MachO/section-offset-overflow.s`
Purpose: negative test for section-offset overflow on Mach-O x86_64. A `.zero 0x100000000` between `.data` and `.const` must trigger `cannot encode offset of section`. Study note: this is container-format size-limit enforcement.
