# Research: sources/llvm-project/llvm/test/MC/ELF/relocation-pc.s

Source group: `group-006913-2f3a25ae86df`
Grouped report: `Docs/researches/groups/group-006913-2f3a25ae86df_research.md`

## `sources/llvm-project/llvm/test/MC/ELF/relocation-pc.s`
Checks raw PC-relative relocations for `loope 0`, `jmp -256`, and `.word 0x42 - .`, with exact negative addends. It is a compact reference for `R_X86_64_PC8/16/32`.
