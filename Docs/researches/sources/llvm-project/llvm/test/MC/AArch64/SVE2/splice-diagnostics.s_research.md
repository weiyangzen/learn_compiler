# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE2/splice-diagnostics.s

Source group: `group-006738-995b22cd1d5b`
Grouped report: `Docs/researches/groups/group-006738-995b22cd1d5b_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2/splice-diagnostics.s`
Negative parser test for `splice`, centered on operand-shape rules rather than numeric lanes or immediates. It checks element-size mismatches, malformed vector lists, illegal predicate decorations (`p0/z`, `p0/m`), restricted predicate range (`p0..p7`), and `movprfx` hazards; this file is important because `splice` has a distinct register-list syntax surface.
