# Research: sources/llvm-project/llvm/test/MC/Mips/msa/test_elm_insve.s

Source group: `group-006928-25304bc82d8c`
Grouped report: `Docs/researches/groups/group-006928-25304bc82d8c_research.md`

## `sources/llvm-project/llvm/test/MC/Mips/msa/test_elm_insve.s`
- Purpose/coverage: encoding checks for vector element insertion from another vector via `insve.b/h/w/d`.
- Notes: This complements the invalid tests that require the source index to be `[0]`. It is the positive oracle for that syntax and encoding family.
