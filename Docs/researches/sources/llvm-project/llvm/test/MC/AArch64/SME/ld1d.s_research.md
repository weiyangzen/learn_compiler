# Research: sources/llvm-project/llvm/test/MC/AArch64/SME/ld1d.s

Source group: `group-006713-61ce7368080c`
Grouped report: `Docs/researches/groups/group-006713-61ce7368080c_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SME/ld1d.s`
- Purpose: positive tests for doubleword tile loads.
- Important symbols/config: horizontal and vertical `ld1d`, brace/no-brace syntax aliases, `[xN, xM, lsl #3]` and `[sp]` forms.
- Dependencies/integration: validates encoding, feature gating, unknown disassembly without SME, and round-trip disassembly.
- Risks/study notes: tile namespace grows to `za0-za7` for `.d`; lane index shrinks to `0-1`, matching the diagnostics file.
