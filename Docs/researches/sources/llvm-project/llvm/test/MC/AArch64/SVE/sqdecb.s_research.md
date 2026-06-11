# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE/sqdecb.s

Source group: `group-006734-8efbb228ad4d`
Grouped report: `Docs/researches/groups/group-006734-8efbb228ad4d_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/sqdecb.s`
Positive `sqdecb` coverage; it spans 64-bit scalar form, mixed `x0,w0` form, aliases where `all` and `mul #1` disappear in disassembly, `pow2`, named `vl*` patterns, and raw numeric patterns `#14..#28`. This file is effectively the specification surface for the `sqdec*` pattern-encoded scalar-decrement family; risk is high pretty-print brittleness.
