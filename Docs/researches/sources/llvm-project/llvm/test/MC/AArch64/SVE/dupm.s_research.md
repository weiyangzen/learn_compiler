# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE/dupm.s

Source group: `group-006729-e2b75bbcf662`
Grouped report: `Docs/researches/groups/group-006729-e2b75bbcf662_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/dupm.s`
Positive MC coverage for `dupm` across byte-, halfword-, word-, and doubleword-repeated logical immediates, with canonical disassembly often collapsing wider repeated constants back to smaller-pattern spellings. This guards logical-immediate canonicalization and encoding reuse across widths.
