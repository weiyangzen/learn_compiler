# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE2p3/luti6-diagnostics.s

Source group: `group-006743-e6e2b73be7e5`
Grouped report: `Docs/researches/groups/group-006743-e6e2b73be7e5_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2p3/luti6-diagnostics.s`
- Purpose: negative tests for `luti6` lookup-table instructions.
- Important symbols/configuration: covers invalid width pairings, invalid tuple element types, out-of-range lane indices for the 16-bit form, and `movprfx` incompatibility.
- Dependencies/integration: assembler semantic checks only.
- Risks/study notes: highlights that the 8-bit form takes a scalar vector register operand `zN`, while the 16-bit form uses a lane-qualified `zN[index]`, with allowed indices restricted to `[0,1]`.
