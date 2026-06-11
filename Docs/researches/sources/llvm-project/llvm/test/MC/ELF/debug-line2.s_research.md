# Research: sources/llvm-project/llvm/test/MC/ELF/debug-line2.s

Source group: `group-006913-2f3a25ae86df`
Grouped report: `Docs/researches/groups/group-006913-2f3a25ae86df_research.md`

## `sources/llvm-project/llvm/test/MC/ELF/debug-line2.s`
Checks that two consecutive `.loc` directives produce two distinct line table states before a single `nop`. This protects the assembler from coalescing logically separate line updates.
