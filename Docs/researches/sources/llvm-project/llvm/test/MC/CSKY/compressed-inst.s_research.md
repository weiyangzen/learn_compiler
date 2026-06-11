# Research: sources/llvm-project/llvm/test/MC/CSKY/compressed-inst.s

Source group: `group-006912-7917a35bf882`
Grouped report: `Docs/researches/groups/group-006912-7917a35bf882_research.md`

## `sources/llvm-project/llvm/test/MC/CSKY/compressed-inst.s`
Purpose: checks optional compression of 32-bit mnemonics into 16-bit encodings when `-enable-csky-asm-compressed-inst=true`. Important examples are `addu32`, `addi32`, `mult32`, `ld32/st32`, and compare/bit-test forms that print as 16-bit instructions; integration is mnemonic rewriting/selection, with risk around asymmetric operand forms compressing incorrectly.
