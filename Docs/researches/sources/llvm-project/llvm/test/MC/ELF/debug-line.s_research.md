# Research: sources/llvm-project/llvm/test/MC/ELF/debug-line.s

Source group: `group-006913-2f3a25ae86df`
Grouped report: `Docs/researches/groups/group-006913-2f3a25ae86df_research.md`

## `sources/llvm-project/llvm/test/MC/ELF/debug-line.s`
Confirms `.loc` directives populate `.debug_line`, including non-instruction data (`.byte`, `.quad`) between locations. It is a low-level byte-for-byte line-table regression rather than a semantic DWARF dump test.
