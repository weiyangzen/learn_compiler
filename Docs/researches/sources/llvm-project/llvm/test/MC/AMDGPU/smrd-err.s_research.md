# Research: sources/llvm-project/llvm/test/MC/AMDGPU/smrd-err.s

Source group: `group-006899-af274a5bde2f`
Grouped report: `Docs/researches/groups/group-006899-af274a5bde2f_research.md`

## `sources/llvm-project/llvm/test/MC/AMDGPU/smrd-err.s`
Purpose: validates VI-specific rejection of high SGPR destination tuples in legacy SMRD instructions, while SI accepts them. Important symbols/configuration: paired `SI` and `NOVI` expectations for `s_load_dwordx4/x8/x16` with destinations near `s103`. Dependencies/integration: targets a subtarget register-availability rule rather than general SMRD syntax. Risks/study notes: concise example that register-file limits differ by generation even when opcode syntax is shared.
