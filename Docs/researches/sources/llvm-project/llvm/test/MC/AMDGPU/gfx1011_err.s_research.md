# Research: sources/llvm-project/llvm/test/MC/AMDGPU/gfx1011_err.s

Source group: `group-006756-34e2d4c87008`
Grouped report: `Docs/researches/groups/group-006756-34e2d4c87008_research.md`

## `sources/llvm-project/llvm/test/MC/AMDGPU/gfx1011_err.s`
- Purpose: negative coverage for instructions intentionally unsupported on `gfx1011/gfx1012`, plus a hardware-register validation check shared under `GFX10`.
- Important symbols/config: rejected features include BVH ray instructions, `image_msaa_load`, `v_dot8c_i32_i4`, and legacy FMA/FMAcc instructions; `s_getreg_b32 ... HW_REG_SHADER_CYCLES` is also expected to fail as an invalid hardware register.
- Integration/risk/study notes: this file defines subtarget boundaries for small RDNA variants and helps keep feature tables precise. It is especially useful as a complement to the positive `gfx1011_dlops.s` file, showing what did not ship even when nearby dot-product features did.
