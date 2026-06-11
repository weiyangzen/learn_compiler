# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE2/sqshrunb-diagnostics.s

Source group: `group-006738-995b22cd1d5b`
Grouped report: `Docs/researches/groups/group-006738-995b22cd1d5b_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2/sqshrunb-diagnostics.s`
Negative parser test for `sqshrunb`, covering immediate ranges, invalid narrowing widths, and `movprfx` incompatibility for the unsigned-output non-rounding family. Its structure matches `sqshrnb-diagnostics.s` but with unsigned narrowing semantics.
