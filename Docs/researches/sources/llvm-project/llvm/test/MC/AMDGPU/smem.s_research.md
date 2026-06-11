# Research: sources/llvm-project/llvm/test/MC/AMDGPU/smem.s

Source group: `group-006899-af274a5bde2f`
Grouped report: `Docs/researches/groups/group-006899-af274a5bde2f_research.md`

## `sources/llvm-project/llvm/test/MC/AMDGPU/smem.s`
Purpose: large scalar-memory test suite for GFX89/GFX9/GFX10 families, covering cache ops, probing, loads/stores, scratch, scalar atomics, and offset-range rules. Important symbols/configuration: many prefixes partition family support and diagnostics; the file covers `s_dcache_*`, `s_atc_probe*`, `s_memrealtime`, `s_store_*`, `s_buffer_*`, `s_scratch_*`, `s_atomic_*`, and `s_buffer_atomic_*` with immediate and SGPR offsets. Dependencies/integration: this is the main MC coverage file for post-SI SMEM forms and their subtarget feature gating. Risks/study notes: especially important for signed vs unsigned offset limits, GFX1012-only support differences, cache policy acceptance, special registers like `tba/tma/ttmp`, and the large scalar atomic opcode matrix.
