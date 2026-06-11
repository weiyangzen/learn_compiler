# Research: sources/llvm-project/llvm/test/MC/RISCV/xqcili-valid.s

Source group: `group-006942-03e669afd1d6`
Grouped report: `Docs/researches/groups/group-006942-03e669afd1d6_research.md`

## `sources/llvm-project/llvm/test/MC/RISCV/xqcili-valid.s`
Positive encoding test for `qc.e.li` and `qc.li`, including min/max representable ranges and compression down to standard `c.li` aliases when the constant fits. Integration role is encode/decode plus alias-selection coverage for large-immediate loads. Risk: alias output depends on whether objdump prefers standard mnemonics. Study note: `qc.e.li x10, 4294967295` disassembling as `li a0, -1` shows the unsigned input is interpreted through 32-bit wrap semantics.
