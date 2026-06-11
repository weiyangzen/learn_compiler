# Research: sources/llvm-project/llvm/test/MC/AMDGPU/gfx11_asm_vop3_dpp16_from_vop2-fake16.s

Source group: `group-006779-24afbe05078c`
Grouped report: `Docs/researches/groups/group-006779-24afbe05078c_research.md`

## `sources/llvm-project/llvm/test/MC/AMDGPU/gfx11_asm_vop3_dpp16_from_vop2-fake16.s`

Purpose: MC-layer regression test for GFX11 AMDGPU assembly/parsing of `*_e64_dpp` VOP3+DPP16 forms, especially instructions that appear to be exposed from VOP2/fake16 families when `-real-true16` is disabled. It validates both accepted encodings and rejected operand combinations.

Important symbols/configuration:
- `RUN:` lines drive `llvm-mc` with `-triple=amdgcn -mcpu=gfx1100`, testing both `+wavefrontsize32` and `+wavefrontsize64`, always with `-real-true16`.
- `not llvm-mc` is used even for positive encoding checks because the file intentionally mixes valid and invalid cases; `FileCheck` splits expectations by prefix.
- Prefixes:
  - `GFX11`: common valid encodings.
  - `W32` / `W64`: wavefront-size-specific valid assembly/encoding output.
  - `W32-ERR` / `W64-ERR`: expected parser failures.
- DPP controls covered exhaustively: `quad_perm`, `row_mirror`, `row_half_mirror`, `row_shl`, `row_shr`, `row_ror`, `row_share`, `row_xmask`, plus `row_mask`, `bank_mask`, `bound_ctrl`, `fi`.
- Modifier coverage includes `clamp`, `mul:2`, `mul:4`, `div:2`, unary `-`, absolute `|...|`, and special operands like `null`, `vcc_lo/hi`, `vcc`, `ttmp15`, `ttmp[14:15]`, scalar singletons, and SGPR pairs.
- Aliases are explicitly checked:
  - `v_cvt_pkrtz_f16_f32_e64_dpp` canonicalizes to `v_cvt_pk_rtz_f16_f32_e64_dpp`.
  - `v_mul_legacy_f32_e64_dpp` canonicalizes to `v_mul_dx9_zero_f32_e64_dpp`.

Dependencies:
- `llvm-mc` assembler behavior and AMDGPU target-specific operand validation.
- `FileCheck` for both encoding and diagnostic matching.
- Auto-generated check comments come from `utils/update_mc_test_checks.py`, so the file depends on LLVM’s test-generation workflow.

Integration role:
- Protects assembler encoding tables and pretty-print/canonicalization for many GFX11 DPP16-enabled VOP3 instructions (`v_add_*`, `v_sub_*`, `v_mul_*`, `v_max_*`, `v_min_*`, bitwise ops, shifts, `v_cndmask_*`, `v_cvt_pk_*`, `v_fmac_*`, `v_ldexp_*`).
- Encodes an important ABI-ish constraint split by wavefront size:
  - W32 accepts single-lane scalar condition/carry operands like `s6`, `s3`, `vcc_lo`, `ttmp15`.
  - W64 rejects those same forms and instead accepts pair operands like `s[12:13]`, `s[6:7]`, `vcc`, `ttmp[14:15]`.
- Also checks printer elision rules: some printed forms drop defaulted flags such as `bound_ctrl:0` and `fi:0`.

Risks:
- The file is highly repetitive and auto-generated, so it is good at catching table regressions but harder for humans to audit for missing instruction families or corner cases.
- Diagnostic checks pin exact source columns (`:[[@LINE-2]]:29:` etc.), which can become brittle if operand spelling changes.
- Coverage is assembler-only: it does not validate execution semantics, scheduling, or downstream codegen.
- Because defaults are printer-normalized, changes in pretty-print policy can cause many unrelated check diffs.

Study notes:
- The visible pattern is “same DPP16 modifier matrix across many opcodes,” suggesting this file is mainly a breadth regression suite for shared parser/encoder logic.
- Watch the wave32/wave64 operand-shape distinction first; it is the main semantic split repeatedly exercised here.
- The `-real-true16` setting matters because many tested instructions are `f16`/packed forms and this file is explicitly about the fake16 path rather than native true16 handling.
- The last operand on carry/condition instructions is the key validation target for many negative cases (`v_add_co_ci_*`, `v_sub*_co_ci_*`, `v_cndmask_*`).
