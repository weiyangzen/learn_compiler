# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE/ld3h-diagnostics.s

Source group: `group-006732-226cf6b15eaa`
Grouped report: `Docs/researches/groups/group-006732-226cf6b15eaa_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/ld3h-diagnostics.s`
Negative diagnostics for `ld3h`. Visible constraints are the multiple-of-3 `mul vl` range, required `lsl #1` scalar+scalar mode, `p0..p7`, three sequential `.h` registers, and rejection of non-sequential lists or `movprfx` adjacency.
