# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE2/srshr-diagnostics.s

Source group: `group-006738-995b22cd1d5b`
Grouped report: `Docs/researches/groups/group-006738-995b22cd1d5b_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2/srshr-diagnostics.s`
Negative immediate-form test for predicated destructive `srshr`, covering width-specific immediate ranges, destination/source identity, width matching, and restricted merging predicates. This file is a good study note for how immediate predicated destructive instructions validate both the shift amount and destructive operand invariant.
