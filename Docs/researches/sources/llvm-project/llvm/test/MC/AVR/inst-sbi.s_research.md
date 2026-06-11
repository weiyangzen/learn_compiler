# Research: sources/llvm-project/llvm/test/MC/AVR/inst-sbi.s

Source group: `group-006911-5f71230b9990`
Grouped report: `Docs/researches/groups/group-006911-5f71230b9990_research.md`

## `sources/llvm-project/llvm/test/MC/AVR/inst-sbi.s`
Tests `sbi A,b` over boundary port/bit values and a symbolic port expression `main`. It exercises 5-bit port plus 3-bit bit-index packing; risk is relocation truncation for symbolic port operands.
