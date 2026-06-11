# Research: sources/llvm-project/llvm/test/MC/ARM/neon-mov-vfp.s

Source group: `group-006908-315ad755b6f6`
Grouped report: `Docs/researches/groups/group-006908-315ad755b6f6_research.md`

## `sources/llvm-project/llvm/test/MC/ARM/neon-mov-vfp.s`
Purpose: checks feature gating between VFP and NEON for scalar lane `vmov` forms, especially that 32-bit lane moves are accepted more broadly while byte/halfword scalar moves require NEON. Important symbols/config: four `RUN` lines cover ARM/Thumb with `-mattr=-neon` expecting failure and `-mattr=+neon` expecting success; `CHECK-DAG`, `VFP-DAG`, and `NEON-DAG` ensure ordering-independent validation. Dependencies/integration: tied to feature predicates in the ARM assembler and to diagnostics emission, not just encoding. Risks/study notes: strong on architectural gating, but only a few representative instructions are sampled; useful for understanding which scalar-lane moves live in shared VFP space versus NEON-only space.
