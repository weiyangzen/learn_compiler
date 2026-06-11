# Research: sources/llvm-project/llvm/test/MC/AMDGPU/gfx1170_asm_vop3_from_vop2_dpp8-fake16.s

Source group: `group-006763-4f43ea746067`
Grouped report: `Docs/researches/groups/group-006763-4f43ea746067_research.md`

## `sources/llvm-project/llvm/test/MC/AMDGPU/gfx1170_asm_vop3_from_vop2_dpp8-fake16.s`
Purpose: DPP8 coverage for VOP2-origin `v_max_num`/`v_min_num` instructions in fake16 mode.

Important symbols/configuration: tests VGPR/SGPR/immediate sources, DPP8 selectors, abs/neg, `mul`, `div`, `clamp`, and `fi` for `f16` and `f32`.

Dependencies/integration: verifies the DPP8 encoding path for VOP3-upgraded VOP2 operations and canonical round-trip printing.

Risks/study notes: smaller than the DPP16 file, but still captures modifier packing; useful for confirming DPP8 reuses the same arithmetic modifier semantics.
