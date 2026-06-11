# Research: sources/llvm-project/llvm/test/MC/AsmParser/comments-x86-darwin-eol-dropped.s

Source group: `group-006911-5f71230b9990`
Grouped report: `Docs/researches/groups/group-006911-5f71230b9990_research.md`

## `sources/llvm-project/llvm/test/MC/AsmParser/comments-x86-darwin-eol-dropped.s`
Regression for Darwin x86 comment parsing: trailing `#` after an instruction must not swallow the next line. It targets end-of-line comment lexing.
