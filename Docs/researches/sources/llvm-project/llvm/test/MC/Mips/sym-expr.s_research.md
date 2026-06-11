# Research: sources/llvm-project/llvm/test/MC/Mips/sym-expr.s

Source group: `group-006929-0c4bf49306ad`
Grouped report: `Docs/researches/groups/group-006929-0c4bf49306ad_research.md`

## `sources/llvm-project/llvm/test/MC/Mips/sym-expr.s`
Parser test for symbol expressions in instruction operands, specifically `jal` targets like `__start + 0x4` and parenthesized negatives. It checks normalized operand printing (`Imm<__start-16>`), so the concern is expression folding/canonicalization in the assembler parser.
