# Research: sources/llvm-project/llvm/test/MC/AArch64/SME/smopa-diagnostics.s

Source group: `group-006713-61ce7368080c`
Grouped report: `Docs/researches/groups/group-006713-61ce7368080c_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SME/smopa-diagnostics.s`
- Purpose: negative tests for both `smopa` width families.
- Important symbols/config: validates tile ranges (`za0-za3` for `.s`, `za0-za7` for `.d`), restricted `/m` predicates, and source width matching (`.b` for `.s`, `.h` for `.d`).
- Dependencies/integration: assembler diagnostics under combined `+sme,+sme-i16i64`.
- Risks/study notes: error text alternates between generic invalid operand and invalid element width, so this file also locks matcher precedence.
