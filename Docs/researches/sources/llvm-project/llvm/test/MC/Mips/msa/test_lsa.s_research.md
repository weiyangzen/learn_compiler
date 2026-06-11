# Research: sources/llvm-project/llvm/test/MC/Mips/msa/test_lsa.s

Source group: `group-006928-25304bc82d8c`
Grouped report: `Docs/researches/groups/group-006928-25304bc82d8c_research.md`

## `sources/llvm-project/llvm/test/MC/Mips/msa/test_lsa.s`
- Purpose/coverage: positive encoding test for scalar `lsa` shifts 1 through 4 in MSA-enabled 32-bit mode.
- Notes: It mirrors `test_dlsa.s` for the 32-bit addressing form. Together they pin the shift-encoding field layout across word and doubleword variants.
