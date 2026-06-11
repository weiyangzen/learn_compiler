# Research: sources/llvm-project/llvm/test/MC/RISCV/rvv/zvvmm.s

Source group: `group-006940-7a0c0a1b5b9f`
Grouped report: `Docs/researches/groups/group-006940-7a0c0a1b5b9f_research.md`

## `sources/llvm-project/llvm/test/MC/RISCV/rvv/zvvmm.s`
Purpose: Positive coverage for integer matrix multiply-accumulate instructions.
Important symbols/configuration: Requires `+experimental-zvvmm`; covers `vmmacc.vv`, `vwmmacc.vv`, `vqmmacc.vv`, `v8wmmacc.vv`.
Dependencies/integration: Straightforward encoding/disassembly/gating checks for `Zvvmm`.
Risks/study notes: Best read alongside `zvvfmm.s` to compare the integer and FP matrix opcode families.
