# Research: sources/llvm-project/llvm/test/MC/RISCV/rv64i-aliases-invalid.s

Source group: `group-006937-701c540c9987`
Grouped report: `Docs/researches/groups/group-006937-701c540c9987_research.md`

## `sources/llvm-project/llvm/test/MC/RISCV/rv64i-aliases-invalid.s`
Negative RV64 alias/pseudo suite for 64-bit `li/la/lla`, RV32-only counter aliases, and shift-immediate range enforcement for both XLEN64 and word forms. It is useful for understanding where RV64 pseudo parsing differs from RV32, especially “constant 64-bit integer” acceptance.
