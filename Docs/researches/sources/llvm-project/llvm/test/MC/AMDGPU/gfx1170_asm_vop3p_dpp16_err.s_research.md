# Research: sources/llvm-project/llvm/test/MC/AMDGPU/gfx1170_asm_vop3p_dpp16_err.s

Source group: `group-006763-4f43ea746067`
Grouped report: `Docs/researches/groups/group-006763-4f43ea746067_research.md`

## `sources/llvm-project/llvm/test/MC/AMDGPU/gfx1170_asm_vop3p_dpp16_err.s`
Purpose: negative tests for illegal operands on DPP16 dot4 instructions.

Important symbols/configuration: rejects SGPRs and immediates in any source slot of `v_dot4_f32_*` DPP16 forms; diagnostics are `invalid operand for instruction`.

Dependencies/integration: exercises operand-class restrictions specific to dot4 DPP16 encodings.

Risks/study notes: important semantic guardrail; the positive non-DPP dot4 tests allow SGPR/immediate sources, so DPP16 is intentionally stricter.
