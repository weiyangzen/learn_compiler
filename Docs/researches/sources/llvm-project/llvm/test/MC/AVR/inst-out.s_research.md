# Research: sources/llvm-project/llvm/test/MC/AVR/inst-out.s

Source group: `group-006911-5f71230b9990`
Grouped report: `Docs/researches/groups/group-006911-5f71230b9990_research.md`

## `sources/llvm-project/llvm/test/MC/AVR/inst-out.s`
Mirror of `inst-in.s` for `out A, Rr`, covering port extremes and symbolic `bar-8`. Risk is port-expression relocation handling and disassembler canonicalization back to `0` with relocation rather than source expression.
