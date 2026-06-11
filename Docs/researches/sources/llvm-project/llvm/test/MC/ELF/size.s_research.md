# Research: sources/llvm-project/llvm/test/MC/ELF/size.s

Source group: `group-006914-abe8b983eb1b`
Grouped report: `Docs/researches/groups/group-006914-abe8b983eb1b_research.md`

## `sources/llvm-project/llvm/test/MC/ELF/size.s`
Purpose: checks `.size` evaluation from an expression involving `.` and another symbol alias. It is a focused symbol-table metadata test; risk is incorrect absolute-expression folding for ELF symbol size fields.
