# Research: sources/llvm-project/llvm/test/MC/ELF/got-relaxed-i386.s

Source group: `group-006913-2f3a25ae86df`
Grouped report: `Docs/researches/groups/group-006913-2f3a25ae86df_research.md`

## `sources/llvm-project/llvm/test/MC/ELF/got-relaxed-i386.s`
Tests x86 i386 GOT relocation relaxation: memory `mov` gets `R_386_GOT32X` by default, while disabling relaxation falls back to `R_386_GOT32`. It isolates the target backend’s relaxable relocation selection.
