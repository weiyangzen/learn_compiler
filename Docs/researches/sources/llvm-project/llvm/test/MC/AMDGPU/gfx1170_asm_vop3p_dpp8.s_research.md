# Research: sources/llvm-project/llvm/test/MC/AMDGPU/gfx1170_asm_vop3p_dpp8.s

Source group: `group-006763-4f43ea746067`
Grouped report: `Docs/researches/groups/group-006763-4f43ea746067_research.md`

## `sources/llvm-project/llvm/test/MC/AMDGPU/gfx1170_asm_vop3p_dpp8.s`
Purpose: positive DPP8 coverage for VOP3P dot4 instructions.

Important symbols/configuration: tests all four `v_dot4_f32_*` variants with `dpp8:[0..7]` and `fi` toggles.

Dependencies/integration: validates DPP8 encoding for dot4 VOP3P instructions and canonical `*_e64_dpp` printing.

Risks/study notes: small but targeted; helpful for comparing DPP8 versus DPP16 legality and field placement on dot4 instructions.
