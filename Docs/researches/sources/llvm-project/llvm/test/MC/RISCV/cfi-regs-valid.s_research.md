# Research: sources/llvm-project/llvm/test/MC/RISCV/cfi-regs-valid.s

Source group: `group-006933-e0d7bb5091e2`
Grouped report: `Docs/researches/groups/group-006933-e0d7bb5091e2_research.md`

## `sources/llvm-project/llvm/test/MC/RISCV/cfi-regs-valid.s`
Purpose: verifies canonical CFI register-name mapping for both numeric `xN` and ABI names across all 32 integer registers. Important directives are two `.cfi_startproc` blocks, one using `x0..x31`, one using `zero..t6`. Integration role: assembler pretty-print and register-map coverage for DWARF directives. Risk/study note: unlike the PPC register test, this file is strictly integer-register focused.
