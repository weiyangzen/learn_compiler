# Research: sources/llvm-project/llvm/test/MC/AArch64/SME/ldr-diagnostics.s

Source group: `group-006713-61ce7368080c`
Grouped report: `Docs/researches/groups/group-006713-61ce7368080c_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SME/ldr-diagnostics.s`
- Purpose: negative tests for SME `ldr za[...]`.
- Important symbols/config: operand must be plain `za`, selector register is `w12-w15`, selector immediate `0-15`, memory is either `[xN]` or `[xN, #imm, mul vl]` with matched offset/immediate.
- Dependencies/integration: assembler diagnostics only.
- Risks/study notes: includes an “unpredictable instruction” case when tile selector and `mul vl` displacement disagree, which is stronger than ordinary syntax rejection.
