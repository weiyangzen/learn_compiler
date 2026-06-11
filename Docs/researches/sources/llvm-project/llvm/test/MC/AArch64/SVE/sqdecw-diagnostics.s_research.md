# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE/sqdecw-diagnostics.s

Source group: `group-006734-8efbb228ad4d`
Grouped report: `Docs/researches/groups/group-006734-8efbb228ad4d_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/sqdecw-diagnostics.s`
Negative `sqdecw` test; it mirrors the other `sqdec*` diagnostics with width-specific rejection (`z0.d` invalid here), `x/w` pairing, `mul #imm`, pattern validation, and vector `movprfx` hazards. Integration role is width-specialized operand policing.
