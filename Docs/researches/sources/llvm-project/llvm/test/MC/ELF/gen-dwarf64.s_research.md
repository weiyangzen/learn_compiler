# Research: sources/llvm-project/llvm/test/MC/ELF/gen-dwarf64.s

Source group: `group-006913-2f3a25ae86df`
Grouped report: `Docs/researches/groups/group-006913-2f3a25ae86df_research.md`

## `sources/llvm-project/llvm/test/MC/ELF/gen-dwarf64.s`
Tests full DWARF64 emission on x86-64 for versions 3 and 5: 64-bit relocations among debug sections, DWARF64 CUs/line tables/range lists, and the fact that `.eh_frame` remains DWARF32. It is the key study file for LLVM’s mixed DWARF64 + EH32 behavior.
