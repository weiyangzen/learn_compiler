# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE/sdiv-diagnostics.s

Source group: `group-006734-8efbb228ad4d`
Grouped report: `Docs/researches/groups/group-006734-8efbb228ad4d_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/sdiv-diagnostics.s`
Negative `sdiv` test; it rejects `.b/.h` widths, enforces tied destination/source operands, and requires restricted predicates `p0..p7`. This documents a common predicated binary-arithmetic operand contract.
