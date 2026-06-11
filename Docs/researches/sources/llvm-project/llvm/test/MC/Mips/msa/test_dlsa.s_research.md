# Research: sources/llvm-project/llvm/test/MC/Mips/msa/test_dlsa.s

Source group: `group-006928-25304bc82d8c`
Grouped report: `Docs/researches/groups/group-006928-25304bc82d8c_research.md`

## `sources/llvm-project/llvm/test/MC/Mips/msa/test_dlsa.s`
- Purpose/coverage: positive encoding test for `dlsa` with immediate shifts 1 through 4 in MSA-enabled 64-bit mode.
- Notes: This is a very focused scalar-instruction coverage file living under the MSA directory because the test runs with `-mattr=+msa`. It complements the invalid range checks in `invalid-64.s`.
