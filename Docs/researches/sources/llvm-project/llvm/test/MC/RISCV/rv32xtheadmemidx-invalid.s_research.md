# Research: sources/llvm-project/llvm/test/MC/RISCV/rv32xtheadmemidx-invalid.s

Source group: `group-006937-701c540c9987`
Grouped report: `Docs/researches/groups/group-006937-701c540c9987_research.md`

## `sources/llvm-project/llvm/test/MC/RISCV/rv32xtheadmemidx-invalid.s`
Negative T-Head indexed-memory suite ensuring RV64-only load/store variants (`lwu*`, `ld*`, `sd*`, and indexed register forms) are rejected on RV32. It is pure gating coverage rather than operand-shape testing.
