# Research: sources/llvm-project/llvm/test/MC/Mips/msa/test_i5.s

Source group: `group-006928-25304bc82d8c`
Grouped report: `Docs/researches/groups/group-006928-25304bc82d8c_research.md`

## `sources/llvm-project/llvm/test/MC/Mips/msa/test_i5.s`
- Purpose/coverage: encoding checks for many 5-bit immediate MSA operations, including `addvi/subvi`, `ceqi`, `clei_*`, `clti_*`, `maxi_*`, and `mini_*`.
- Notes: This file is useful for signed-vs-unsigned immediate semantics across element widths. It complements `test_bit.s` and `test_i8.s` to cover most compact immediate classes used by MSA ALU ops.
