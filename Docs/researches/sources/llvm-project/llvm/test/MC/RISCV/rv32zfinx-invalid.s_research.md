# Research: sources/llvm-project/llvm/test/MC/RISCV/rv32zfinx-invalid.s

Source group: `group-006937-701c540c9987`
Grouped report: `Docs/researches/groups/group-006937-701c540c9987_research.md`

## `sources/llvm-project/llvm/test/MC/RISCV/rv32zfinx-invalid.s`
Negative `zfinx` suite ensuring FP-register-based syntax is rejected, classic FP loads/stores aren’t accepted, invalid moves/error modes are caught, and `Zdinx` double forms either trip even-register rules or missing-extension checks. It is a good study file for the “FP in integer registers” model.
