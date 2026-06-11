# Research: sources/llvm-project/llvm/test/MC/ELF/crel-32.s

Source group: `group-006913-2f3a25ae86df`
Grouped report: `Docs/researches/groups/group-006913-2f3a25ae86df_research.md`

## `sources/llvm-project/llvm/test/MC/ELF/crel-32.s`
Tests CREL emission on 32-bit big-endian ARM, where `-crel` forces RELA-like encoded relocation data even though ARM usually uses REL. It covers architecture-sensitive relocation section typing and addend display.
