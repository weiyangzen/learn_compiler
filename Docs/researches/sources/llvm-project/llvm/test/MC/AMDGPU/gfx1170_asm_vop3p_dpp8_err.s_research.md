# Research: sources/llvm-project/llvm/test/MC/AMDGPU/gfx1170_asm_vop3p_dpp8_err.s

Source group: `group-006763-4f43ea746067`
Grouped report: `Docs/researches/groups/group-006763-4f43ea746067_research.md`

## `sources/llvm-project/llvm/test/MC/AMDGPU/gfx1170_asm_vop3p_dpp8_err.s`
Purpose: negative tests for illegal DPP8 dot4 syntax.

Important symbols/configuration: rejects stray DPP16-only controls like `row_mask`, and rejects SGPR/immediate operands for DPP8 dot4 instructions.

Dependencies/integration: pins parser restrictions for the DPP8 flavor of dot4 operations.

Risks/study notes: this file makes the DPP8/DPP16 split explicit: DPP8 accepts only the `dpp8:[...]` control and vector operands.
