# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE2/sqdmullt-diagnostics.s

Source group: `group-006738-995b22cd1d5b`
Grouped report: `Docs/researches/groups/group-006738-995b22cd1d5b_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2/sqdmullt-diagnostics.s`
Diagnostic companion for `sqdmullt`, exercising invalid indexed registers, lane ranges, illegal widening widths, and `movprfx` sequencing. Integration role is straightforward MC parser validation for the top-half saturating widening multiply.
