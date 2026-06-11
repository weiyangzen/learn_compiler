# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE/dupm-diagnostics.s

Source group: `group-006729-e2b75bbcf662`
Grouped report: `Docs/researches/groups/group-006729-e2b75bbcf662_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/dupm-diagnostics.s`
Negative test for `dupm`, focused on whether immediates are valid logical immediates for the chosen element width and on movprfx sequencing restrictions. It documents that the operand is not an arbitrary integer but must fit the logical-immediate encoder.
