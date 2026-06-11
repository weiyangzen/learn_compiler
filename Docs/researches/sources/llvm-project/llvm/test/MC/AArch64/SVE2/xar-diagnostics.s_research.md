# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE2/xar-diagnostics.s

Source group: `group-006740-bc0d78a15891`
Grouped report: `Docs/researches/groups/group-006740-bc0d78a15891_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2/xar-diagnostics.s`
Negative test for `xar`. It checks immediate ranges by element size (`[1,8]`, `[1,16]`, `[1,32]`, `[1,64]`), element-width matching across operands, and the special movprfx hazard after predicated `movprfx`.

Integration role: covers both parser validation and post-parse unpredictability diagnostics. Study note: the movprfx check is especially important because it tests instruction-combination rules, not just standalone syntax.
