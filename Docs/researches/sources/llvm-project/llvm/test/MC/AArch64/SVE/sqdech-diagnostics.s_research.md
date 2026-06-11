# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE/sqdech-diagnostics.s

Source group: `group-006734-8efbb228ad4d`
Grouped report: `Docs/researches/groups/group-006734-8efbb228ad4d_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/sqdech-diagnostics.s`
Negative `sqdech` coverage; it follows the same destination/matching-operand/pattern/multiplier structure as `sqdecd`, but for vector `.h` semantics and related `movprfx` hazards. It mainly exists to pin width-specific acceptance.
