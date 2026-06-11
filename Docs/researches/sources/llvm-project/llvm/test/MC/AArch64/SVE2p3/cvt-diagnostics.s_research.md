# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE2p3/cvt-diagnostics.s

Source group: `group-006743-e6e2b73be7e5`
Grouped report: `Docs/researches/groups/group-006743-e6e2b73be7e5_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2p3/cvt-diagnostics.s`
- Purpose: negative tests for SVE2p3 conversion instructions: `fcvtzsn`, `fcvtzun`, `scvtf`, `scvtflt`, `ucvtf`, and `ucvtflt`.
- Important symbols/configuration: validates bad vector-list shapes, wrong source/destination widths, and `movprfx` incompatibility diagnostics; vector-list rule requires two consecutive SVE vectors starting at an even register.
- Dependencies/integration: assembler semantic checking only; `FileCheck` verifies exact wording for invalid operand, invalid width, and unpredictability errors.
- Risks/study notes: this file documents several operand contracts more clearly than the positive tests, especially tuple-register constraints and the fact that these ops are not allowed after `movprfx`.
