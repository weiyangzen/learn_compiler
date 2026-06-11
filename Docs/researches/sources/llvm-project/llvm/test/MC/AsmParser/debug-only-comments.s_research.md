# Research: sources/llvm-project/llvm/test/MC/AsmParser/debug-only-comments.s

Source group: `group-006911-5f71230b9990`
Grouped report: `Docs/researches/groups/group-006911-5f71230b9990_research.md`

## `sources/llvm-project/llvm/test/MC/AsmParser/debug-only-comments.s`
Ensures `-g` on input with only comments still produces debug sections and a `<stdin>` source name. It is a regression around empty-source debug info emission.
