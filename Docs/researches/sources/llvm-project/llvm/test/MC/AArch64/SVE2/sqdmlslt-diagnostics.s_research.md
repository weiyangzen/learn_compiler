# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE2/sqdmlslt-diagnostics.s

Source group: `group-006738-995b22cd1d5b`
Grouped report: `Docs/researches/groups/group-006738-995b22cd1d5b_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2/sqdmlslt-diagnostics.s`
Negative parser test for `sqdmlslt`, checking out-of-range indexed source registers, lane bounds, invalid widening widths, and predicated `movprfx` diagnostics. It is structurally parallel to `sqdmlslb-diagnostics.s`, making it useful for half-selection comparisons.
