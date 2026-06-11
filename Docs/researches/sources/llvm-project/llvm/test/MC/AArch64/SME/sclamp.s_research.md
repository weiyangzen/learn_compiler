# Research: sources/llvm-project/llvm/test/MC/AArch64/SME/sclamp.s

Source group: `group-006713-61ce7368080c`
Grouped report: `Docs/researches/groups/group-006713-61ce7368080c_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SME/sclamp.s`
- Purpose: positive tests for `sclamp` over `.b/.h/.s/.d`.
- Important symbols/config: includes a compatibility sequence with unpredicated `movprfx z23, z27` before each width form.
- Dependencies/integration: checks instruction encoding plus `movprfx` coexistence in the assembler.
- Risks/study notes: useful as a hazard-model reference; unlike many SME ops here, `sclamp` has no predicate operands itself.
