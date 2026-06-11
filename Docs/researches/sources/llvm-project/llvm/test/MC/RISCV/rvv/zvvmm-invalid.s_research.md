# Research: sources/llvm-project/llvm/test/MC/RISCV/rvv/zvvmm-invalid.s

Source group: `group-006940-7a0c0a1b5b9f`
Grouped report: `Docs/researches/groups/group-006940-7a0c0a1b5b9f_research.md`

## `sources/llvm-project/llvm/test/MC/RISCV/rvv/zvvmm-invalid.s`
Purpose: Negative tests for integer matrix MAC instructions rejecting mask operands.
Important symbols/configuration: Uses `+experimental-zvvmm`; verifies `vmmacc`, `vwmmacc`, `vqmmacc`, `v8wmmacc` all reject `v0.t`.
Dependencies/integration: Confirms these instructions are unmasked-only in assembler syntax.
Risks/study notes: Small but important ISA semantic guardrail; easy to regress if generic vector mask parsing leaks in.
