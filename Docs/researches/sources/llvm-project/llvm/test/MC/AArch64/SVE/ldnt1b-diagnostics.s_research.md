# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE/ldnt1b-diagnostics.s

Source group: `group-006732-226cf6b15eaa`
Grouped report: `Docs/researches/groups/group-006732-226cf6b15eaa_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/ldnt1b-diagnostics.s`
Negative diagnostics for non-temporal byte loads `ldnt1b`. Beyond the `mul vl` range and `p0..p7` restriction, the key visible rule is result typing: `.b` is valid, while `.h` is an invalid width and `.s/.d` are invalid operands; vector-list misuse and `movprfx` hazards are also covered.
