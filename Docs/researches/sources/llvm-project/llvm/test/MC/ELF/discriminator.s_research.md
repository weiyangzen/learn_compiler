# Research: sources/llvm-project/llvm/test/MC/ELF/discriminator.s

Source group: `group-006913-2f3a25ae86df`
Grouped report: `Docs/researches/groups/group-006913-2f3a25ae86df_research.md`

## `sources/llvm-project/llvm/test/MC/ELF/discriminator.s`
Tests `.loc ... discriminator 1` by checking both the relocation in `.rel.debug_line` and the decoded line table showing discriminator `1`. Integration-wise it covers extended line-table state beyond plain line/column.
