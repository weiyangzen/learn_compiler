# Research: sources/llvm-project/llvm/test/MC/Mips/mips1/invalid-mips4-wrong-error.s

Source group: `group-006924-8f8ef532d532`
Grouped report: `Docs/researches/groups/group-006924-8f8ef532d532_research.md`

## `sources/llvm-project/llvm/test/MC/Mips/mips1/invalid-mips4-wrong-error.s`
- Purpose/coverage: regression test for MIPS4-era features on MIPS1 where the desired failure is “feature not enabled,” not a secondary parse error.
- Integration/risk/study notes: includes non-zero `fcc` branch-likely forms and MIPS3/4-style memory ops; complements the larger `invalid-mips4.s` suite by emphasizing diagnostic class.
