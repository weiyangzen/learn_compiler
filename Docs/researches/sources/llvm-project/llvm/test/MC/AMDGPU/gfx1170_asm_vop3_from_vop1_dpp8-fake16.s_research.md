# Research: sources/llvm-project/llvm/test/MC/AMDGPU/gfx1170_asm_vop3_from_vop1_dpp8-fake16.s

Source group: `group-006763-4f43ea746067`
Grouped report: `Docs/researches/groups/group-006763-4f43ea746067_research.md`

## `sources/llvm-project/llvm/test/MC/AMDGPU/gfx1170_asm_vop3_from_vop1_dpp8-fake16.s`
Purpose: DPP8 coverage for the same VOP1-origin FP8/BF8 conversion instructions in fake16 mode.

Important symbols/configuration: uses `dpp8:[...]` permutations on both explicit `_e64_dpp` and shorter `_dpp` spellings; tests `byte_sel` values 0..3.

Dependencies/integration: binds VOP1-origin conversion instructions to the GFX1170 DPP8 encoding path and canonical printer behavior.

Risks/study notes: compact file; useful for comparing DPP8 encodings against the DPP16 variants and against the real-true16 companion file.
