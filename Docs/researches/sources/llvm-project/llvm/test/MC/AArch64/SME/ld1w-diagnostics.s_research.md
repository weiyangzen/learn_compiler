# Research: sources/llvm-project/llvm/test/MC/AArch64/SME/ld1w-diagnostics.s

Source group: `group-006713-61ce7368080c`
Grouped report: `Docs/researches/groups/group-006713-61ce7368080c_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SME/ld1w-diagnostics.s`
- Purpose: negative tests for `ld1w`.
- Important symbols/config: tiles are `za[0-3]{h,v}.s`, lane range `0-3`, indexed memory requires `lsl #2`, predicate requires `/z`.
- Dependencies/integration: assembler error text checks.
- Risks/study notes: complements the positive file by defining the exact acceptance envelope for singleword tile loads.
