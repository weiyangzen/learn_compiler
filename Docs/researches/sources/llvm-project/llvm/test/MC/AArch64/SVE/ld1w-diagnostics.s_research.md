# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE/ld1w-diagnostics.s

Source group: `group-006732-226cf6b15eaa`
Grouped report: `Docs/researches/groups/group-006732-226cf6b15eaa_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/ld1w-diagnostics.s`
Negative coverage for `ld1w` diagnostics. Visible constraints are `mul vl` immediates in `[-8, 7]`, predicate restriction to `p0..p7`, single-register vector lists only, scalar+scalar requiring `lsl #2`, scalar+vector rules around `uxtw`/`sxtw #2`, vector+immediate multiples of 4 in `[0, 124]`, and the `movprfx` unpredictability warning.
