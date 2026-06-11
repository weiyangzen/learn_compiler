# Research: sources/llvm-project/llvm/test/MC/Mips/msa/test_mi10.s

Source group: `group-006928-25304bc82d8c`
Grouped report: `Docs/researches/groups/group-006928-25304bc82d8c_research.md`

## `sources/llvm-project/llvm/test/MC/Mips/msa/test_mi10.s`
- Purpose/coverage: encoding checks for MSA memory loads `ld.b/h/w/d` across boundary offsets, including negative, zero, middle, and maximum aligned values for each element size.
- Notes: This is a practical companion to the invalid memory-offset tests. It clarifies the signed offset range and alignment rules implied by the diagnostics in `msa/invalid.s`.
