# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE/ldff1d-diagnostics.s

Source group: `group-006732-226cf6b15eaa`
Grouped report: `Docs/researches/groups/group-006732-226cf6b15eaa_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/ldff1d-diagnostics.s`
Negative parser test for `ldff1d`. It rejects `.b/.h/.s` result widths, limits predicates to `p0..p7`, requires scalar+scalar `lsl #3`, enforces scalar+vector shift/extend `#3`, constrains vector+immediate indices to multiples of 8 in `[0, 248]`, and bans `movprfx` adjacency.
