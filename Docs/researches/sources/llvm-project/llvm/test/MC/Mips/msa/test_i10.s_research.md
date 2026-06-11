# Research: sources/llvm-project/llvm/test/MC/Mips/msa/test_i10.s

Source group: `group-006928-25304bc82d8c`
Grouped report: `Docs/researches/groups/group-006928-25304bc82d8c_research.md`

## `sources/llvm-project/llvm/test/MC/Mips/msa/test_i10.s`
- Purpose/coverage: encoding checks for 10-bit signed immediate vector loads `ldi.b/h/w/d`.
- Notes: This is a compact immediate-format oracle. It pairs well with the invalid MSA suite, which checks the exact `-1025..1024` bounds these encodings rely on.
