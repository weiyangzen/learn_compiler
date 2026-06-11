# Research: sources/llvm-project/llvm/test/MC/AMDGPU/gfx11_asm_vop3_features.s

Source group: `group-006787-452041a7b881`
Grouped report: `Docs/researches/groups/group-006787-452041a7b881_research.md`

## `sources/llvm-project/llvm/test/MC/AMDGPU/gfx11_asm_vop3_features.s`

- Purpose: mixed positive/negative feature test for GFX11 VOP3 edge cases, especially wave-size-dependent compare destinations, packed-operand restrictions, and preservation of half-selection bits.
- Important coverage:
  - `v_cmp_class_f16_e64` accepts inline FP constant `0.5` in `src2` and must keep it as an inline constant, not spill it into a literal.
  - Destination legality depends on wavefront size: `s[10:11]` is valid for `W64` and invalid for `W32`; `s10` is the inverse.
  - `v_cmpx_class_f16_e64 v1.l, 0.5` verifies the VOPCX form with inline constant encoding.
- Restriction tests: `v_dot2_f16_f16_*` and `v_dot2_bf16_bf16_*` reject illegal packed-lane/op_sel combinations and reject SGPRs in vector-only source positions across plain, `dpp`, and `quad_perm` forms.
- Encoding-specific check: `v_mul_f16_e64 v5.h, v1.h, v2.l` confirms high-half selection is preserved and emitted as `op_sel:[1,0,1]`, guarding against zeroing bits 8-15.
- Dependencies/integration: uses both encoding checks and error-stream checks through `llvm-mc`/`FileCheck`; it is a targeted regression suite for parser + encoder feature gates rather than broad opcode coverage.
- Risks/study notes: coverage is surgical, not exhaustive. The most instructive pattern is that wavefront size affects legal scalar destination width for compare results, while packed half operands impose extra structural rules beyond generic VOP3 syntax.
