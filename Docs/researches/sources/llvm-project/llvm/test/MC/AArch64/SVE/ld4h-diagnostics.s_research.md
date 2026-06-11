# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE/ld4h-diagnostics.s

Source group: `group-006732-226cf6b15eaa`
Grouped report: `Docs/researches/groups/group-006732-226cf6b15eaa_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/ld4h-diagnostics.s`
Negative diagnostics for `ld4h`. It locks down multiple-of-4 `mul vl` ranges, `lsl #1` scalar+scalar addressing, `p0..p7`, four sequential `.h` registers, wrong-count rejection, and `movprfx` incompatibility.
