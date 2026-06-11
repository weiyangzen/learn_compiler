# Research: sources/llvm-project/llvm/test/MC/AArch64/expr-bad-symbol.s

Source group: `group-006752-45bc15958535`
Grouped report: `Docs/researches/groups/group-006752-45bc15958535_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/expr-bad-symbol.s`
Purpose: parse diagnostic for malformed symbol reference inside an address expression. It intentionally ends `#1*6*4*@` to provoke `expected a symbol reference`; integration is expression lexer/parser robustness.
