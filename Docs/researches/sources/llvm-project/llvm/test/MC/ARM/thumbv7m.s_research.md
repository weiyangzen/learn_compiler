# Research: sources/llvm-project/llvm/test/MC/ARM/thumbv7m.s

Source group: `group-006910-b747c5ce598d`
Grouped report: `Docs/researches/groups/group-006910-b747c5ce598d_research.md`

## `sources/llvm-project/llvm/test/MC/ARM/thumbv7m.s`
Purpose: checks v7M-only `mrs`/`msr` system registers `basepri`, `basepri_max`, and `faultmask`, while ensuring v6 targets reject them. Integration role is profile-gated system-register parsing. Risk: low, but names and exact instruction validity are architecture-sensitive.
