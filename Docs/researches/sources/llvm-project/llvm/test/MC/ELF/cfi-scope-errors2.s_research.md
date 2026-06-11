# Research: sources/llvm-project/llvm/test/MC/ELF/cfi-scope-errors2.s

Source group: `group-006913-2f3a25ae86df`
Grouped report: `Docs/researches/groups/group-006913-2f3a25ae86df_research.md`

## `sources/llvm-project/llvm/test/MC/ELF/cfi-scope-errors2.s`
A narrower no-crash regression for two `.cfi_startproc` directives without closing the first. It overlaps with the previous file but specifically documents D51695 behavior.
