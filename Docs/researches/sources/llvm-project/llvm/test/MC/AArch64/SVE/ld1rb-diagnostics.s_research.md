# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE/ld1rb-diagnostics.s

Source group: `group-006731-aa2e3efe2fb2`
Grouped report: `Docs/researches/groups/group-006731-aa2e3efe2fb2_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/ld1rb-diagnostics.s`
Purpose: negative coverage for `ld1rb`, the replicated byte scalar load. Important checks enforce immediate range `[0,63]`, restricted predicates, and MOVPRFX incompatibility. Integration role: validates the simpler scalar-address replicated-load syntax. Risks/study notes: unlike `ld1b`, there are no gather/vector-base forms here.
