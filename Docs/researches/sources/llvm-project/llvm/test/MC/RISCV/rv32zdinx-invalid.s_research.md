# Research: sources/llvm-project/llvm/test/MC/RISCV/rv32zdinx-invalid.s

Source group: `group-006937-701c540c9987`
Grouped report: `Docs/researches/groups/group-006937-701c540c9987_research.md`

## `sources/llvm-project/llvm/test/MC/RISCV/rv32zdinx-invalid.s`
Negative RV32 `zdinx` test covering even-X-register requirements for double-precision in integer regs, rejection of classic FP registers/load-store syntax, invalid moves, invalid names, and RM validation. It cleanly distinguishes `Zdinx` semantics from ordinary `D` semantics.
