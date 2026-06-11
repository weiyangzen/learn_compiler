# Research: sources/llvm-project/llvm/test/MC/AMDGPU/gfx1030_new.s

Source group: `group-006756-34e2d4c87008`
Grouped report: `Docs/researches/groups/group-006756-34e2d4c87008_research.md`

## `sources/llvm-project/llvm/test/MC/AMDGPU/gfx1030_new.s`
- Purpose: positive enablement test for new `gfx1030`-class instructions and operand forms, especially new atomics, BVH/image opcodes, depctr syntax, ST-mode scratch loads, and legacy-FMA reintroductions.
- Important symbols/config: notable symbols are `buffer_atomic_csub`, `global_atomic_csub`, `global_load/store_*_addtid`, `image_bvh*_intersect_ray`, `image_msaa_load`, `s_waitcnt_depctr` symbolic counter syntax, `s_getreg_b32` hwreg aliases, `scratch_load_* ... lds`, and `v_fma_legacy_f32` / `v_fmac_legacy_f32`.
- Integration/risk/study notes: this file is effectively the positive mirror of `gfx1030_err.s`, showing the exact syntax that should assemble once features are enabled. It is high-value for studying how new RDNA2 parser features compose, but it is also fragile because it spans many unrelated subsystems in one file.
