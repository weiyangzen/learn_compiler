# Research: sources/llvm-project/llvm/test/MC/AMDGPU/gfx1170_asm_vop3_from_vop1_dpp16-fake16.s

Source group: `group-006763-4f43ea746067`
Grouped report: `Docs/researches/groups/group-006763-4f43ea746067_research.md`

## `sources/llvm-project/llvm/test/MC/AMDGPU/gfx1170_asm_vop3_from_vop1_dpp16-fake16.s`
Purpose: DPP16 coverage for VOP1-origin FP8/BF8 conversion instructions in fake16 mode.

Important symbols/configuration: exercises `quad_perm`, `row_mask`, and `bank_mask` on E64 DPP forms, plus shorter alias forms like `v_cvt_f32_fp8 v1, v2 quad_perm:[...]` that print either `_dpp` or `_e64_dpp` depending on modifiers such as `byte_sel`.

Dependencies/integration: ties VOP1 lowering to the DPP16 operand parser/encoder and printer canonicalization.

Risks/study notes: good file for studying when the assembler picks compact `_dpp` syntax versus explicit `_e64_dpp`; extra modifiers force E64 printing.
