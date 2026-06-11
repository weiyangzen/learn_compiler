# Research: sources/llvm-project/llvm/test/MC/AMDGPU/gfx1030_unsupported.s

Source group: `group-006756-34e2d4c87008`
Grouped report: `Docs/researches/groups/group-006756-34e2d4c87008_research.md`

## `sources/llvm-project/llvm/test/MC/AMDGPU/gfx1030_unsupported.s`
- Purpose: targeted negative test for unsupported variant forms on `gfx1030`, mainly DPP/SDWA exclusions and an unavailable opcode.
- Important symbols/config: `v_fmac_legacy_f32_dpp` and `_sdwa` must fail with variant-specific diagnostics, and `v_mul_lo_i32` must fail as unsupported on this GPU.
- Integration/risk/study notes: this file is small but important because it distinguishes “instruction unsupported” from “variant unsupported,” which usually come from different matcher paths. It helps prevent accidental inheritance of DPP/SDWA support when a base mnemonic is added.
