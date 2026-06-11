# Research: sources/llvm-project/llvm/test/MC/AsmParser/dot-symbol-non-absolute.s

Source group: `group-006911-5f71230b9990`
Grouped report: `Docs/researches/groups/group-006911-5f71230b9990_research.md`

## `sources/llvm-project/llvm/test/MC/AsmParser/dot-symbol-non-absolute.s`
Rejects `.= foo + 10` because location-counter assignments require absolute expressions. It tests expression-class validation.
