# Research: sources/llvm-project/llvm/test/MC/AArch64/SME/rdsvl-diagnostics.s

Source group: `group-006713-61ce7368080c`
Grouped report: `Docs/researches/groups/group-006713-61ce7368080c_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SME/rdsvl-diagnostics.s`
- Purpose: negative tests for `rdsvl`.
- Important symbols/config: immediate index must be an integer in `[-32, 31]`; non-immediate operands are rejected with the same range diagnostic.
- Dependencies/integration: assembler diagnostic coverage.
- Risks/study notes: very small file, but it pins the signed immediate range exactly.
