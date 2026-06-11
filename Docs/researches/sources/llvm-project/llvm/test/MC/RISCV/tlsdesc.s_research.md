# Research: sources/llvm-project/llvm/test/MC/RISCV/tlsdesc.s

Source group: `group-006941-7c6273a5c037`
Grouped report: `Docs/researches/groups/group-006941-7c6273a5c037_research.md`

## `sources/llvm-project/llvm/test/MC/RISCV/tlsdesc.s`
Purpose: verifies TLS descriptor relocation syntax and diagnostics. Important symbols/config: `%tlsdesc_hi`, `%tlsdesc_load_lo`, `%tlsdesc_add_lo`, `%tlsdesc_call`, RV32 `lw` vs RV64 `ld`, optional `R_RISCV_RELAX`, and explicit invalid-usage checks under `ERR`. Dependencies/integration: high-value relocation test spanning assembler syntax, operand-class validation, and object disassembly; risk/study note: one of the more ABI-sensitive MC tests in this set.
