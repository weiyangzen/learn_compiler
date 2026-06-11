# Research: sources/llvm-project/llvm/test/MC/RISCV/xqcilo-aliases-valid.s

Source group: `group-006942-03e669afd1d6`
Grouped report: `Docs/researches/groups/group-006942-03e669afd1d6_research.md`

## `sources/llvm-project/llvm/test/MC/RISCV/xqcilo-aliases-valid.s`
Alias syntax test for `xqcilo` zero-offset load/store spellings. It demonstrates that `qc.e.lb/lbu/lh/lhu/lw/sb/sh/sw rd, (rs1)` canonicalize to ordinary `0(rs1)` memory forms, and for `lw/sw` may already print as compressed standard aliases. Integration role is parser sugar coverage separate from range-heavy main tests. Risk: some checks rely on default aliasing into standard compressed instructions rather than printing the custom mnemonic. Study note: this file shows the extension integrates with the normal memory-operand parser.
