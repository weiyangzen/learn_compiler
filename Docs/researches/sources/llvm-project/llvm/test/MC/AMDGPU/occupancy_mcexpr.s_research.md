# Research: sources/llvm-project/llvm/test/MC/AMDGPU/occupancy_mcexpr.s

Source group: `group-006899-af274a5bde2f`
Grouped report: `Docs/researches/groups/group-006899-af274a5bde2f_research.md`

## `sources/llvm-project/llvm/test/MC/AMDGPU/occupancy_mcexpr.s`
Purpose: validates the `occupancy(...)` MC expression by folding assembler-time resource inputs into integer occupancy values. Important symbols/configuration: `.set` symbols such as `occupancy_init_one`, `occupancy_numsgpr_gfx10_eight`, and `occupancy_numvgpr_ten` are checked in emitted assembly under `ASM`. Dependencies/integration: exercises target-specific expression evaluation rather than instruction encoding, using the `amdhsa` triple. Risks/study notes: the file is structured as threshold tests for initialization, SGPR counts on different generations, and VGPR granularity effects; it is a concise map of occupancy-sensitive parameter edges visible to the assembler.
