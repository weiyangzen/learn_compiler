# Research: sources/llvm-project/llvm/test/MC/Mips/mt/invalid.s

Source group: `group-006928-25304bc82d8c`
Grouped report: `Docs/researches/groups/group-006928-25304bc82d8c_research.md`

## `sources/llvm-project/llvm/test/MC/Mips/mt/invalid.s`
- Purpose/coverage: negative operand tests for MT instructions `dmt`, `emt`, `dvpe`, and `evpe`, ensuring bad scalar/register/memory forms are rejected.
- Notes: The file explicitly leaves `mftr/mttr` invalid coverage as a `FIXME`, which is handled by neighboring alias-specific files instead. It is a narrow operand-validator suite, not full MT coverage.
