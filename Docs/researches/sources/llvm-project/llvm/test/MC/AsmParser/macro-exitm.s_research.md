# Research: sources/llvm-project/llvm/test/MC/AsmParser/macro-exitm.s

Source group: `group-006911-5f71230b9990`
Grouped report: `Docs/researches/groups/group-006911-5f71230b9990_research.md`

## `sources/llvm-project/llvm/test/MC/AsmParser/macro-exitm.s`
Exercises `.exitm` in repeats and conditional branches to ensure macro expansion stops at the right scope. Risk is incorrect unwinding of nested expansion contexts.
