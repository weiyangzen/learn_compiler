# Research: sources/llvm-project/llvm/test/MC/AsmParser/dollars-in-identifiers.s

Source group: `group-006911-5f71230b9990`
Grouped report: `Docs/researches/groups/group-006911-5f71230b9990_research.md`

## `sources/llvm-project/llvm/test/MC/AsmParser/dollars-in-identifiers.s`
Shows `$` may appear in identifiers on this target, both in `.globl` and expression contexts. Risk is lexer confusion with immediate syntax on other targets.
