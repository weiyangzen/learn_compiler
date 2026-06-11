# Research: sources/llvm-project/llvm/test/MC/ELF/cfi-rel-offset.s

Source group: `group-006913-2f3a25ae86df`
Grouped report: `Docs/researches/groups/group-006913-2f3a25ae86df_research.md`

## `sources/llvm-project/llvm/test/MC/ELF/cfi-rel-offset.s`
Tests `.cfi_rel_offset` after explicit CFA state changes, ensuring relative offsets are translated correctly as CFA context evolves. It is more integration-heavy than `cfi-rel-offset2.s` because it composes multiple CFI directives before and after the relative-offset operations.
