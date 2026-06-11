# Research: sources/llvm-project/llvm/test/MC/AArch64/SME/mova-diagnostics.s

Source group: `group-006713-61ce7368080c`
Grouped report: `Docs/researches/groups/group-006713-61ce7368080c_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SME/mova-diagnostics.s`
- Purpose: exhaustive negative tests for `mova`/`mov` tile-vector transfers.
- Important symbols/config: validates restricted predicates, legal tile families per element width, row register range, lane limits (`.b/.h/.s/.d/.q`), and vector element-width matching.
- Dependencies/integration: drives the assembler’s alias handling because both `mova` and `mov` spellings are checked.
- Risks/study notes: this is a key semantic contract file; it documents the width-to-tile-range mapping and the ambiguous-failure behavior for vector-to-tile forms.
