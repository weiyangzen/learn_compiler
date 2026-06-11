# Research: sources/llvm-project/llvm/test/MC/ELF/comdat-declaration-errors.s

Source group: `group-006913-2f3a25ae86df`
Grouped report: `Docs/researches/groups/group-006913-2f3a25ae86df_research.md`

## `sources/llvm-project/llvm/test/MC/ELF/comdat-declaration-errors.s`
Rejects malformed COMDAT section declarations: invalid group name and invalid linkage token. It is parser validation for `.section ...,"G",...,...,comdat`.
