# Research: sources/llvm-project/llvm/test/MC/AsmParser/directive-err-diagnostics.s

Source group: `group-006911-5f71230b9990`
Grouped report: `Docs/researches/groups/group-006911-5f71230b9990_research.md`

## `sources/llvm-project/llvm/test/MC/AsmParser/directive-err-diagnostics.s`
Regression for `.error` diagnostics: wrong argument types should point precisely, and `.error` inside a false conditional should not leak secondary diagnostics. Integration role is error handling plus conditional suppression.
