# Research: sources/llvm-project/llvm/test/MC/Mips/msa/test_elm_insert_msa64.s

Source group: `group-006928-25304bc82d8c`
Grouped report: `Docs/researches/groups/group-006928-25304bc82d8c_research.md`

## `sources/llvm-project/llvm/test/MC/Mips/msa/test_elm_insert_msa64.s`
- Purpose/coverage: MSA64-only encoding check for `insert.d`.
- Notes: Like `fill.d`, this isolates the 64-bit lane form so it cannot be masked by the 32-bit suite. It is a narrow but necessary coverage point for element insertion.
