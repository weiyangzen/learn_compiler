# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE2/sqdmlslb-diagnostics.s

Source group: `group-006738-995b22cd1d5b`
Grouped report: `Docs/researches/groups/group-006738-995b22cd1d5b_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2/sqdmlslb-diagnostics.s`
Negative `sqdmlslb` coverage for invalid indexed registers, bad lane bounds, illegal widening widths, and predicated `movprfx` hazards. This anchors diagnostics for saturating doubling multiply-subtract long bottom-half parsing.
