# Research: sources/llvm-project/llvm/test/MC/AMDGPU/gfx13_asm_vop2_err.s

Source group: `group-006863-fff29239ce82`
Grouped report: `Docs/researches/groups/group-006863-fff29239ce82_research.md`

## `sources/llvm-project/llvm/test/MC/AMDGPU/gfx13_asm_vop2_err.s`
- Purpose: negative test file for DPP-related operand validation on GFX13 VOP2 instructions. It ensures unsupported instruction classes fail with precise diagnostics instead of assembling incorrectly.
- Important configuration: a single `RUN` line invokes `not llvm-mc ... -show-encoding` and checks stderr with `FileCheck --strict-whitespace`, so exact source-column placement in diagnostics matters.
- Important symbols and forms: all cases are intentionally invalid, mainly 64-bit VOP2-like operations (`v_fmac_f64`, `v_add_f64`, `v_mul_f64`, `v_max_num_f64`, `v_min_num_f64`, `v_lshlrev_b64`) combined with `dpp8`, `quad_perm`, or `row_share`. It also rejects fused forms with inline literals (`v_fmamk_*`, `v_fmaak_*`) when DPP-style modifiers are attached.
- Dependencies/integration role: this file exercises the assembler’s operand-class gating rather than encoding. It protects the parser/validator boundary by proving that unsupported DPP modifiers do not leak into instruction families that lack a valid operand form.
- Risks: if instruction tables are broadened carelessly, these cases could start assembling and hide a semantic bug behind valid syntax. Since the checks key on “not a valid operand” at exact columns, even diagnostic wording or operand-position changes can require synchronized test updates.
- Study notes: the repeated use of three modifier families (`dpp8`, `quad_perm`, `row_share`) suggests the validator must reject DPP operands consistently across multiple syntax entry points, not just one spelling.
