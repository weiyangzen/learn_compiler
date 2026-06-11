# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE2/sqcadd.s

Source group: `group-006738-995b22cd1d5b`
Grouped report: `Docs/researches/groups/group-006738-995b22cd1d5b_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2/sqcadd.s`
Positive encoding test for `sqcadd` on all widths with both allowed rotations and one legal `movprfx` case. It binds the complex-rotation immediate encoding, SVE2/SME gating, and disassembly spelling; study note is that this is a compact model for immediate-field encoding tests with no indexed lanes.
