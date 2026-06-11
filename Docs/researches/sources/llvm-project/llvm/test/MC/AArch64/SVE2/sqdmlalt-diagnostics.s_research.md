# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE2/sqdmlalt-diagnostics.s

Source group: `group-006738-995b22cd1d5b`
Grouped report: `Docs/researches/groups/group-006738-995b22cd1d5b_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2/sqdmlalt-diagnostics.s`
Negative parser test for `sqdmlalt`, checking indexed source register range, lane range, invalid widening widths, and predicated `movprfx` sequencing. Its integration role is the same as other indexed saturating widening forms: strict MC operand diagnostics.
