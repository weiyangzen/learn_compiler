# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE/uqdecp.s

Source group: `group-006736-7fc6dee2d270`
Grouped report: `Docs/researches/groups/group-006736-7fc6dee2d270_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/uqdecp.s`
Positive MC test for `uqdecp` on scalar destinations and vector destinations with predicate operands. It checks accepted predicate widths, implicit predicate suffix inference (`p0` canonicalized to `p0.h/s/d` depending on destination), feature gating, and MOVPRFX compatibility; study the difference between scalar `x0/wzr` and vector `z0.{h,s,d}` encodings.
