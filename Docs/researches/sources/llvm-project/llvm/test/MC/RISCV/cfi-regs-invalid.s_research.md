# Research: sources/llvm-project/llvm/test/MC/RISCV/cfi-regs-invalid.s

Source group: `group-006933-e0d7bb5091e2`
Grouped report: `Docs/researches/groups/group-006933-e0d7bb5091e2_research.md`

## `sources/llvm-project/llvm/test/MC/RISCV/cfi-regs-invalid.s`
Purpose: negative test for invalid RISC-V CFI register names. Important invalid operands are `x00` and `a8` inside `.cfi_offset`. Integration role: DWARF register-name parser diagnostics. Risk/study note: tiny but necessary because CFI parsers often accept looser syntax than instruction parsers.
