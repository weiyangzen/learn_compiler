# Research: sources/llvm-project/llvm/test/MC/AsmParser/macro-at-pseudo-variable.s

Source group: `group-006911-5f71230b9990`
Grouped report: `Docs/researches/groups/group-006911-5f71230b9990_research.md`

## `sources/llvm-project/llvm/test/MC/AsmParser/macro-at-pseudo-variable.s`
Positive tests for `\@` and `\+` expansion across macros, `.irp`, `.irpc`, `.rept`, and `.rep`. Study note: only real macro instantiations increment `\@`, while repeat/iteration constructs do not.
