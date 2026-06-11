# Research: sources/llvm-project/llvm/test/MC/AMDGPU/gfx9-asm-err.s

Source group: `group-006885-5ae6e486b7f7`
Grouped report: `Docs/researches/groups/group-006885-5ae6e486b7f7_research.md`

## `sources/llvm-project/llvm/test/MC/AMDGPU/gfx9-asm-err.s`
- Purpose: focused GFX9 error test for `gfx900`, aimed at malformed operands and GFX9-specific unsupported operations rather than broad feature exclusion.
- Important configuration: `not llvm-mc -triple=amdgcn -mcpu=gfx900`; `FileCheck` prefix is `GFX9ERR`.
- Important symbols/cases: too-few-operands on `global_load_*` and `scratch_load_*`; unsupported opcodes like `global_load_lds_dword`; unsupported system message op id in `s_sendmsg`; forbidden literals in `*_u16_e64` and conversion forms; invalid DPP-style modifier on `v_cvt_u32_f64`.
- Dependencies: `llvm-mc` parser and semantic validator, especially operand-count checking, literal-acceptance rules, and GPU-specific message support.
- Integration role: complements broad unsupported-instruction files by testing parser diagnostics that should trigger before or alongside feature checks.
- Risks: column-number checks are not present, so it is less brittle than `_err_pos` files, but exact wording still matters; mixed parser-vs-feature failures can change if validation order changes.
- Study notes: this file shows where GFX9 tightened literal handling for some VOP forms and where unsupported features are surfaced as semantic rather than syntax errors.
