# Research: sources/llvm-project/llvm/test/MC/AMDGPU/gfx11_asm_vop2_t16_err.s

Source group: `group-006775-69f70d96afa7`
Grouped report: `Docs/researches/groups/group-006775-69f70d96afa7_research.md`

## `sources/llvm-project/llvm/test/MC/AMDGPU/gfx11_asm_vop2_t16_err.s`
Purpose: exhaustive negative test for true16 subregister operand validation, especially illegal `.h`/`.l` uses with disallowed registers or operand positions.
Important configuration: runs for both `wavefrontsize32` and `wavefrontsize64` with `+real-true16`; checks diagnostics only.
Important symbols/patterns: rejects many `v*_f16_*` e32 and DPP forms when destination or source uses invalid lane-qualified `v255.{h,l}`, and also rejects bad operand mixes for `v_fmaak_f16_e32`, `v_fmamk_f16_e32`, and `v_ldexp_f16`.
Dependencies: depends on true16 operand-class validation, subregister-aware parser logic, and stable diagnostic positions.
Integration role: this is the strict boundary test for the true16 syntax introduced by the positive DPP8/DPP16 files, ensuring the assembler does not silently accept impossible subregister encodings.
Risks/study notes: the repeated failures make the rule visible: lane-qualified true16 operands are accepted only for a constrained register/position subset, and `v255` is a recurring invalid case; reading this beside `gfx11_asm_vop2_dpp8.s` clarifies which `.l`/`.h` forms are meant to be legal.
