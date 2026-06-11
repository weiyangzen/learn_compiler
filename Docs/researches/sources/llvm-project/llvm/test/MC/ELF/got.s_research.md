# Research: sources/llvm-project/llvm/test/MC/ELF/got.s

Source group: `group-006913-2f3a25ae86df`
Grouped report: `Docs/researches/groups/group-006913-2f3a25ae86df_research.md`

## `sources/llvm-project/llvm/test/MC/ELF/got.s`
Ensures x86-64 emits `R_X86_64_GOT32` and relaxable `R_X86_64_GOTPCRELX`, and does not invent `_GLOBAL_OFFSET_TABLE_` as a side effect. It is a concise GOT relocation baseline.
