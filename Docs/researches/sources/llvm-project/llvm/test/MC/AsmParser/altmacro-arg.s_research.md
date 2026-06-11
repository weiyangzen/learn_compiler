# Research: sources/llvm-project/llvm/test/MC/AsmParser/altmacro-arg.s

Source group: `group-006911-5f71230b9990`
Grouped report: `Docs/researches/groups/group-006911-5f71230b9990_research.md`

## `sources/llvm-project/llvm/test/MC/AsmParser/altmacro-arg.s`
Checks alternate macro mode argument expansion, argument concatenation, `.irp` behavior, and switching back with `.noaltmacro`. Important symbols are macro parameters like `\a`, `\ra`, `\rax`; risk is lexical differences between altmacro and normal macro expansion.
