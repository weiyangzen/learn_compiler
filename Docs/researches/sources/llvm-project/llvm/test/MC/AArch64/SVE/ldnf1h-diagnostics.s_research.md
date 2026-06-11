# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE/ldnf1h-diagnostics.s

Source group: `group-006732-226cf6b15eaa`
Grouped report: `Docs/researches/groups/group-006732-226cf6b15eaa_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/ldnf1h-diagnostics.s`
Negative diagnostics for `ldnf1h`. It fixes the allowed `mul vl` range for `.h/.s/.d` results, the `p0..p7` predicate restriction, single-register vector-list syntax, and the `movprfx` hazard; this is the non-fault analogue of the `ldff1h` diagnostics but with simpler addressing.
