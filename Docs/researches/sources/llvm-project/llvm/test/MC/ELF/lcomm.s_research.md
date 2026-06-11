# Research: sources/llvm-project/llvm/test/MC/ELF/lcomm.s

Source group: `group-006913-2f3a25ae86df`
Grouped report: `Docs/researches/groups/group-006913-2f3a25ae86df_research.md`

## `sources/llvm-project/llvm/test/MC/ELF/lcomm.s`
Checks `.lcomm` creates local `.bss` objects with correct size and sequential offsets, including a very large 32 MiB object. It is the local-storage analogue of the `.comm` tests.
