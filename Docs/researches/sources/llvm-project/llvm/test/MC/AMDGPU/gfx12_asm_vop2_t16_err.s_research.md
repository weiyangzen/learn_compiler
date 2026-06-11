# Research: sources/llvm-project/llvm/test/MC/AMDGPU/gfx12_asm_vop2_t16_err.s

Source group: `group-006826-c28dbb0037c8`
Grouped report: `Docs/researches/groups/group-006826-c28dbb0037c8_research.md`

## `sources/llvm-project/llvm/test/MC/AMDGPU/gfx12_asm_vop2_t16_err.s`
- Purpose: negative tests for true16 (`+real-true16`) operand legality, especially half-register `.h`/`.l` combinations that must not use narrow forms.
- Important configuration: `gfx1200`, `+real-true16`, error-only `llvm-mc` run with exact diagnostic column checks.
- Important symbols/forms: failures cover `_dpp`, `_e32`, `v_fmaak_f16_e32`, `v_fmamk_f16_e32`, and true16 half-register operands like `v255.h` / `v255.l`; `v_ldexp_f16` is also checked with mixed operand shapes.
- Dependencies: true16 operand parser, subregister validation, and instruction-specific legality rules.
- Integration role: prevents invalid true16 narrow encodings from being accepted before promotion or op-select rewriting.
- Risks and study notes: boundary cases concentrate on `v255` and half selectors, so this is a legality fence more than a full behavioral matrix; diagnostic stability matters because column numbers are asserted.
