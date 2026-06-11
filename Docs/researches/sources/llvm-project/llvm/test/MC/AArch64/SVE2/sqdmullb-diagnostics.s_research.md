# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE2/sqdmullb-diagnostics.s

Source group: `group-006738-995b22cd1d5b`
Grouped report: `Docs/researches/groups/group-006738-995b22cd1d5b_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2/sqdmullb-diagnostics.s`
Negative coverage for `sqdmullb`, validating indexed register limits, lane bounds, illegal widening widths, and `movprfx` hazards. It is the saturating/doubling widening-multiply counterpart to `smullb-diagnostics.s`.
