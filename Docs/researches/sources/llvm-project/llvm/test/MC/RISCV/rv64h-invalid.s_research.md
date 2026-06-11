# Research: sources/llvm-project/llvm/test/MC/RISCV/rv64h-invalid.s

Source group: `group-006937-701c540c9987`
Grouped report: `Docs/researches/groups/group-006937-701c540c9987_research.md`

## `sources/llvm-project/llvm/test/MC/RISCV/rv64h-invalid.s`
Small negative hypervisor test for RV64, matching the RV32 file except `hlv.wu` is no longer RV64-gated. It remains mostly about `H` extension gating and zero-only offset enforcement.
