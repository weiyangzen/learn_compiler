# Research: sources/llvm-project/llvm/test/MC/AMDGPU/gfx1170_asm_vop3_from_vop2_dpp8.s

Source group: `group-006763-4f43ea746067`
Grouped report: `Docs/researches/groups/group-006763-4f43ea746067_research.md`

## `sources/llvm-project/llvm/test/MC/AMDGPU/gfx1170_asm_vop3_from_vop2_dpp8.s`
Purpose: real-true16 version of the DPP8 VOP2-origin tests.

Important symbols/configuration: same DPP8 operand/modifier matrix, plus `.l`/`.h` and `op_sel` coverage for `f16`.

Dependencies/integration: validates that half-lane syntax survives DPP8 lowering and disassembly correctly.

Risks/study notes: useful for spotting which true16 cases merely change printed syntax versus which add explicit `op_sel` annotations.
