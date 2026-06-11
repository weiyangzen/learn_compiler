# Research: sources/llvm-project/llvm/test/MC/AsmParser/directive_file-g.s

Source group: `group-006911-5f71230b9990`
Grouped report: `Docs/researches/groups/group-006911-5f71230b9990_research.md`

## `sources/llvm-project/llvm/test/MC/AsmParser/directive_file-g.s`
Tests that command-line `-g` does not override explicit `.file/.loc` directives, and that only line-table info is emitted in this case. It documents current divergence from GCC on compile-unit emission.
