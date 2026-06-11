# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE/ext-diagnostics.s

Source group: `group-006729-e2b75bbcf662`
Grouped report: `Docs/researches/groups/group-006729-e2b75bbcf662_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/ext-diagnostics.s`
Negative test for `ext`, validating tied destination/source operands, `.b`-only width support, byte-offset range `[0,255]`, and predicated-MOVPRFX restrictions. It documents that `ext` is byte-oriented even in SVE and not generalized to wider element suffixes.
