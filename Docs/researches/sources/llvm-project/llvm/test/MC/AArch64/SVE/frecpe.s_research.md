# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE/frecpe.s

Source group: `group-006731-aa2e3efe2fb2`
Grouped report: `Docs/researches/groups/group-006731-aa2e3efe2fb2_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/frecpe.s`
Purpose: positive encode/decode coverage for `frecpe` on `.h/.s/.d`. Important configuration: standard SVE/SME/unknown harness, but no MOVPRFX compatibility section because the instruction is intentionally incompatible. Integration role: pins opcode bytes and feature requirements for reciprocal-estimate unary forms. Risks/study notes: pair this with the diagnostics file to understand the explicit MOVPRFX ban.
