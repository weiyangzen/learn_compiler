# Research: sources/llvm-project/llvm/test/MC/MachO/ARM/nop-thumb-padding.s

Source group: `group-006918-8120d75fa46c`
Grouped report: `Docs/researches/groups/group-006918-8120d75fa46c_research.md`

## `sources/llvm-project/llvm/test/MC/MachO/ARM/nop-thumb-padding.s`
Purpose: verifies Thumb padding on older ARMv6 Darwin uses `C046` (`mov r8, r8`) rather than Thumb-2 `nop`. It checks the repeated padding pattern around an aligned `adds`. Study note: this is another architecture-version-specific codegen policy test.
