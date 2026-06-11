# Research: sources/llvm-project/llvm/test/MC/AMDGPU/gfx13_asm_vop3_from_vop2.s

Source group: `group-006870-f7cc614cd17d`
Grouped report: `Docs/researches/groups/group-006870-f7cc614cd17d_research.md`

## `sources/llvm-project/llvm/test/MC/AMDGPU/gfx13_asm_vop3_from_vop2.s`
This is an LLVM MC test for `gfx1310` VOP2-derived instructions emitted as VOP3 `e64` forms. It mixes positive encoding checks with deliberate wavefront-size-dependent failures, using `not llvm-mc` so the file can contain both accepted and rejected cases.

Important symbols/configuration:
- Runs split on `+wavefrontsize32` vs `+wavefrontsize64`, always with `+real-true16`.
- Check prefixes separate behavior:
  - `W32`/`W64` for accepted assembly+encoding.
  - `W32-ERR`/`W64-ERR` for expected diagnostics.
  - `GFX13` for cases valid regardless of wavefront size.
- Carry/condition forms are the main wavefront-sensitive cases: `v_add_co_ci_u32_e64`, `v_sub_co_ci_u32_e64`, `v_subrev_co_ci_u32_e64`, `v_cndmask_b32_e64`.
- The file stresses operand-class coverage: VGPRs, SGPRs, paired SGPRs (`s[12:13]`, `vcc`, `exec`, `ttmp[14:15]`), inline literals (`0.5`, `-1`), 32-bit literals, `src_scc`, `null`, neg/abs, `clamp`, `mul`, `div`.
- Alias/canonicalization is also checked, e.g. `v_cvt_pkrtz_f16_f32_e64` disassembles as `v_cvt_pk_rtz_f16_f32_e64`, and `v_mul_legacy_f32_e64` as `v_mul_dx9_zero_f32_e64`.

Dependencies and integration role:
- Depends on LLVM’s AMDGPU assembler/parser, wavefront-mode validation rules, and FileCheck diagnostics matching.
- Serves as a matrix test for operand legality plus exact encoding across many VOP2-to-VOP3 promotions, especially where condition/carry operands change shape between wave32 and wave64.

Risks:
- Because the file is massive and pattern-generated, a backend regression could be masked if only a subset of encodings is conceptually distinct.
- The `not llvm-mc` harness means the whole file expects at least one failure; debugging an unexpected pass/fail can be less direct than in isolated positive/negative tests.
- Canonical output names may differ from input aliases, so consumers must distinguish spelling normalization from true semantic differences.
- Wave32/wave64 legality is encoded implicitly through accepted register classes (`s6`/`s3` vs `s[12:13]`/`s[6:7]`), so this file is easy to misread without that context.

Study notes:
- The first blocks are the clearest examples of wavefront-dependent operand validation: single SGPR carry operands are accepted in `wave32`, SGPR pairs in `wave64`.
- Repeated arithmetic/logical families (`add`, `sub`, `and`, `or`, `xor`, `min/max`, `mul`, shifts) are useful for spotting which encoding bytes represent opcode vs shared modifier state.
- Compare 32-bit, 16-bit, and 64-bit forms to see how operand pairing and literal handling scale across operand widths.
