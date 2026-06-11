# Research: sources/llvm-project/llvm/test/MC/RISCV/rv32m-invalid.s

Source group: `group-006937-701c540c9987`
Grouped report: `Docs/researches/groups/group-006937-701c540c9987_research.md`

## `sources/llvm-project/llvm/test/MC/RISCV/rv32m-invalid.s`
Focused negative RV32M test ensuring RV64-only `*w` multiply/divide/remainder instructions are rejected on RV32. Integration role is simple XLEN gating coverage for the `M` extension; low complexity, high specificity.
