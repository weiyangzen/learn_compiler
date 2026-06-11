# Research: sources/llvm-project/llvm/test/MC/AsmParser/expr_symbol_modifiers.s

Source group: `group-006911-5f71230b9990`
Grouped report: `Docs/researches/groups/group-006911-5f71230b9990_research.md`

## `sources/llvm-project/llvm/test/MC/AsmParser/expr_symbol_modifiers.s`
Tests `@GOTPCREL` attachment rules on expressions, including invalid use without symbols and modifier propagation over sums. Study note: modifiers bind to symbol-containing subexpressions, not plain constants.
