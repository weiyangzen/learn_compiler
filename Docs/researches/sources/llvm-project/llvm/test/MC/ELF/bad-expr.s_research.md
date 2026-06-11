# Research: sources/llvm-project/llvm/test/MC/ELF/bad-expr.s

Source group: `group-006913-2f3a25ae86df`
Grouped report: `Docs/researches/groups/group-006913-2f3a25ae86df_research.md`

## `sources/llvm-project/llvm/test/MC/ELF/bad-expr.s`
Negative test for invalid relocation/subtraction expressions: `x-__executable_start` and `bar - foo@got` must be rejected. It targets expression classification in the ELF assembler; the risks are diagnostic wording and source locations, which this file intentionally freezes.
