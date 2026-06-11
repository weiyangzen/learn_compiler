# Research: sources/llvm-project/llvm/test/MC/RISCV/rvv/zvksed-invalid.s

Source group: `group-006940-7a0c0a1b5b9f`
Grouped report: `Docs/researches/groups/group-006940-7a0c0a1b5b9f_research.md`

## `sources/llvm-project/llvm/test/MC/RISCV/rvv/zvksed-invalid.s`
Purpose: Negative overlap test for SM4 round vector-scalar form.
Important symbols/configuration: Uses `+zve64x,+zvksed`; checks `vsm4r.vs v10, v10`.
Dependencies/integration: Asserts vector register-group overlap rejection.
Risks/study notes: Very targeted; complements the broader positive file.
