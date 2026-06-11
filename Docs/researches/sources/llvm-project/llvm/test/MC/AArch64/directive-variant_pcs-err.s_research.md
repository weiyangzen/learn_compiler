# Research: sources/llvm-project/llvm/test/MC/AArch64/directive-variant_pcs-err.s

Source group: `group-006752-45bc15958535`
Grouped report: `Docs/researches/groups/group-006752-45bc15958535_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/directive-variant_pcs-err.s`
Purpose: negative parsing tests for `.variant_pcs`. It requires a symbol operand and no trailing tokens; integration is ELF symbol attribute parsing, with risk around accepting malformed directives too loosely.
