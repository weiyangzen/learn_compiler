# Research: sources/llvm-project/llvm/test/MC/ELF/bad-expr3.s

Source group: `group-006913-2f3a25ae86df`
Grouped report: `Docs/researches/groups/group-006913-2f3a25ae86df_research.md`

## `sources/llvm-project/llvm/test/MC/ELF/bad-expr3.s`
Same class as `bad-expr2.s`, but for a data directive: `.long foo - bar` across sections is illegal. Together these two files distinguish instruction and data-expression diagnostics while covering the same underlying section-difference restriction.
