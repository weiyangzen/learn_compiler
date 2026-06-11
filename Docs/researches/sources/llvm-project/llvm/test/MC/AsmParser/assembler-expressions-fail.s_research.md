# Research: sources/llvm-project/llvm/test/MC/AsmParser/assembler-expressions-fail.s

Source group: `group-006911-5f71230b9990`
Grouped report: `Docs/researches/groups/group-006911-5f71230b9990_research.md`

## `sources/llvm-project/llvm/test/MC/AsmParser/assembler-expressions-fail.s`
Negative test for `.if` on non-absolute expressions involving labels in `.text`. It verifies the assembler rejects location-dependent conditionals without cascading extra errors.
