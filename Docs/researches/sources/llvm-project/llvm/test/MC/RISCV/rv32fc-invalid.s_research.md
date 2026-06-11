# Research: sources/llvm-project/llvm/test/MC/RISCV/rv32fc-invalid.s

Source group: `group-006937-701c540c9987`
Grouped report: `Docs/researches/groups/group-006937-701c540c9987_research.md`

## `sources/llvm-project/llvm/test/MC/RISCV/rv32fc-invalid.s`
Negative RV32 compressed-single test for `+c,+f`, checking `FPRC` restrictions and 4-byte-aligned offset ranges for `c.flw*`/`c.fsw*`. It integrates as compressed-FP operand-range coverage; risk is message brittleness around exact range text.
