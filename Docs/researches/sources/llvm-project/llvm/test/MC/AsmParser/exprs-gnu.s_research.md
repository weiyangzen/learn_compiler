# Research: sources/llvm-project/llvm/test/MC/AsmParser/exprs-gnu.s

Source group: `group-006911-5f71230b9990`
Grouped report: `Docs/researches/groups/group-006911-5f71230b9990_research.md`

## `sources/llvm-project/llvm/test/MC/AsmParser/exprs-gnu.s`
Simple precedence/alternate-operator test: `3 ! ~12` should parse as GNU-as style `3 | ~12` equivalent result `15`. It protects GNU compatibility in expression parsing.
