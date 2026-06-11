# Research: sources/llvm-project/llvm/test/MC/AArch64/SME/psel-diagnostics.s

Source group: `group-006713-61ce7368080c`
Grouped report: `Docs/researches/groups/group-006713-61ce7368080c_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SME/psel-diagnostics.s`
- Purpose: negative tests for predicate select instruction `psel`.
- Important symbols/config: requires predicate element suffix on the indexed source, `w12-w15` base register, and width-specific immediate ranges.
- Dependencies/integration: assembler diagnostics only.
- Risks/study notes: immediate range depends on predicate element width, mirroring tile-lane rules elsewhere in SME.
