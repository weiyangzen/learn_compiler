# Research: sources/llvm-project/llvm/test/MC/AMDGPU/gfx11_asm_vop2_err-fake16.s

Source group: `group-006775-69f70d96afa7`
Grouped report: `Docs/researches/groups/group-006775-69f70d96afa7_research.md`

## `sources/llvm-project/llvm/test/MC/AMDGPU/gfx11_asm_vop2_err-fake16.s`
Purpose: negative test for literal-operand validation in fake16 mode.
Important configuration: runs `llvm-mc` with `gfx1100` and `-real-true16`, using `-filetype=null` and checking only diagnostics.
Important symbols/patterns: exercises `v_fmaak_*` and `v_fmamk_*` with two distinct literals, expecting `only one unique literal operand is allowed`.
Dependencies: depends on precise column-number diagnostics via `FileCheck` and on assembler literal-sharing rules for VOP2 mixed immediate forms.
Integration role: isolates a small but important parser/operand-selection rule without DPP involvement.
Risks/study notes: this file is intentionally narrow; because it checks exact columns, small parser wording or tokenization shifts can break it even if the semantic restriction remains correct.
