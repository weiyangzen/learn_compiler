# Research: sources/llvm-project/llvm/test/MC/AArch64/SME/ld1d-diagnostics.s

Source group: `group-006713-61ce7368080c`
Grouped report: `Docs/researches/groups/group-006713-61ce7368080c_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SME/ld1d-diagnostics.s`
- Purpose: negative tests for `ld1d` operand validation.
- Important symbols/config: accepted tiles are `za[0-7]{h,v}.d`; selector lanes are only `0-1`; memory index must be `x` register with required `lsl #3`.
- Dependencies/integration: assembler diagnostic coverage only.
- Risks/study notes: this file makes the element-size-scaled addressing rule explicit; the required shift is part of the semantic contract.
