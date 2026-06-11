# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE2p3/directive-arch-negative.s

Source group: `group-006743-e6e2b73be7e5`
Grouped report: `Docs/researches/groups/group-006743-e6e2b73be7e5_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2p3/directive-arch-negative.s`
- Purpose: verifies `.arch` can enable then disable `sve2p3`, and that subsequent instructions are rejected.
- Important symbols/configuration: `.arch armv9-a+sve2p3` followed by `.arch armv9-a+nosve2p3`; `addqp` is used as the probe instruction.
- Dependencies/integration: exercises assembler directive state management rather than opcode encoding.
- Risks/study notes: narrow but important for feature-lifetime semantics; confirms later directives override earlier ones.
