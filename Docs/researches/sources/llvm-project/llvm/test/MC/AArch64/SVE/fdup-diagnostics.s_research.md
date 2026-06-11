# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE/fdup-diagnostics.s

Source group: `group-006730-28ecb008d421`
Grouped report: `Docs/researches/groups/group-006730-28ecb008d421_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/fdup-diagnostics.s`
- Negative test for unpredicated FP immediate duplication `fdup`.
- Rejects non-encodable FP immediates and marks `fdup` as unpredictable after both predicated and unpredicated `movprfx`, with the expected replacement hint.
- Integration role is semantic validation for the alias that broadcasts an FP immediate into an SVE vector.
