# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE2/sqdmlslbt-diagnostics.s

Source group: `group-006738-995b22cd1d5b`
Grouped report: `Docs/researches/groups/group-006738-995b22cd1d5b_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2/sqdmlslbt-diagnostics.s`
Negative file for `sqdmlslbt`, limited to illegal element widths and predicated `movprfx` incompatibility. It is a small but important harness entry because these simpler non-indexed variants still need explicit parser and sequencing coverage.
