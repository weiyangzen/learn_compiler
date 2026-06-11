# Research: sources/llvm-project/llvm/test/MC/AArch64/SME/sclamp-diagnostics.s

Source group: `group-006713-61ce7368080c`
Grouped report: `Docs/researches/groups/group-006713-61ce7368080c_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SME/sclamp-diagnostics.s`
- Purpose: negative tests for scalar clamp vector instruction `sclamp`.
- Important symbols/config: all three Z operands must share width; predicated `movprfx` before `sclamp` is diagnosed as unpredictable.
- Dependencies/integration: assembler semantics and `movprfx` hazard analysis.
- Risks/study notes: complements the positive file by distinguishing valid unpredicated `movprfx` from invalid predicated `movprfx`.
