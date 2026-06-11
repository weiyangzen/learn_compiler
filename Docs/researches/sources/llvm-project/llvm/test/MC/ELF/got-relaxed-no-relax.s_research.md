# Research: sources/llvm-project/llvm/test/MC/ELF/got-relaxed-no-relax.s

Source group: `group-006913-2f3a25ae86df`
Grouped report: `Docs/researches/groups/group-006913-2f3a25ae86df_research.md`

## `sources/llvm-project/llvm/test/MC/ELF/got-relaxed-no-relax.s`
Checks cases that must not use relaxable GOT relocations on x86-64: `@GOT`, `@GOTPCREL(%rip)`, and literal `.long foo@GOTPCREL`. This protects against over-aggressive relocation relaxation.
