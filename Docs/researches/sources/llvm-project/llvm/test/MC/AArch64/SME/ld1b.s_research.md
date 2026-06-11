# Research: sources/llvm-project/llvm/test/MC/AArch64/SME/ld1b.s

Source group: `group-006713-61ce7368080c`
Grouped report: `Docs/researches/groups/group-006713-61ce7368080c_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SME/ld1b.s`
- Purpose: positive encode/decode coverage for SME `ld1b` horizontal and vertical tile loads.
- Important symbols/config: tests both braced and unbraced tile syntax, `[xN, xM]` and `[sp]`, and all-caps parsing normalization.
- Dependencies/integration: same MC/object/disassembly round-trip pattern as other SME instruction tests.
- Risks/study notes: byte form uniquely takes unshifted index registers; horizontal vs vertical is reflected by the second encoding byte toggling between `0x00/0x80` patterns.
