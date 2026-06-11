# Research: sources/llvm-project/llvm/test/MC/RISCV/rvv/zvknh-invalid.s

Source group: `group-006940-7a0c0a1b5b9f`
Grouped report: `Docs/researches/groups/group-006940-7a0c0a1b5b9f_research.md`

## `sources/llvm-project/llvm/test/MC/RISCV/rvv/zvknh-invalid.s`
Purpose: Negative overlap tests for SHA-2 vector instructions.
Important symbols/configuration: Uses `+zve64x,+zvknha`; checks both `vsha2ms` and compression ops `vsha2ch/vsha2cl` for destination overlap with either source.
Dependencies/integration: Confirms register-group conflict checking for hash-specific vector ops.
Risks/study notes: The paired cases show both source operands are protected against overlap here.
