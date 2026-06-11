# Research: sources/llvm-project/llvm/test/MC/RISCV/rv32h-invalid.s

Source group: `group-006937-701c540c9987`
Grouped report: `Docs/researches/groups/group-006937-701c540c9987_research.md`

## `sources/llvm-project/llvm/test/MC/RISCV/rv32h-invalid.s`
Small negative test for hypervisor-only instructions on RV32, with one extra check that `hlv.b` accepts only zero offset syntax. It pins extension gating for `H` and RV64-only `hlv.wu`; risk is low, but it depends on exact combined requirement-string formatting.
