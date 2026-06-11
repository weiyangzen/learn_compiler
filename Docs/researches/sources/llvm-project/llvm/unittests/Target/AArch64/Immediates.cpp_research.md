# Research: sources/llvm-project/llvm/unittests/Target/AArch64/Immediates.cpp

Source group: `group-007264-958a6cbc09a4`
Grouped report: `Docs/researches/groups/group-007264-958a6cbc09a4_research.md`

## `sources/llvm-project/llvm/unittests/Target/AArch64/Immediates.cpp`
- Purpose: checks legality of scalable add immediates accepted by `AArch64TargetLowering::isLegalAddScalableImmediate`.
- Important symbols/config: `Tests` enumerate accepted/rejected immediates for `addvl`-style whole-vector multiples and `inc/dec[h|w|d]` element-count multiples.
- Dependencies/integration: target is created with `+sve2`, then a real `AArch64Subtarget` exposes `TargetLowering`.
- Risks/study notes: this is a compact spec for immediate encoding ranges and divisibility constraints; failures here likely indicate backend encoding-policy regressions, not parser issues.
