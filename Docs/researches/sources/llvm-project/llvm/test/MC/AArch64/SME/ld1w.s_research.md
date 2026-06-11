# Research: sources/llvm-project/llvm/test/MC/AArch64/SME/ld1w.s

Source group: `group-006713-61ce7368080c`
Grouped report: `Docs/researches/groups/group-006713-61ce7368080c_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SME/ld1w.s`
- Purpose: positive tests for `ld1w` horizontal and vertical forms.
- Important symbols/config: brace/no-brace aliases, scaled index form `[xN, xM, lsl #2]`, `[sp]`.
- Dependencies/integration: standard LLVM MC + objdump + FileCheck workflow.
- Risks/study notes: valid `.s` tiles are `za0-za3`; this file is a good reference for how addressing scale tracks element width.
