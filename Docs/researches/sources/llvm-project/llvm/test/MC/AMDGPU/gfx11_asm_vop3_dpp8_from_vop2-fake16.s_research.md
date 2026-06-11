# Research: sources/llvm-project/llvm/test/MC/AMDGPU/gfx11_asm_vop3_dpp8_from_vop2-fake16.s

Source group: `group-006784-2f66c4882df2`
Grouped report: `Docs/researches/groups/group-006784-2f66c4882df2_research.md`

## `sources/llvm-project/llvm/test/MC/AMDGPU/gfx11_asm_vop3_dpp8_from_vop2-fake16.s`
- Purpose: regression coverage for GFX11 VOP2-derived `*_e64_dpp` instructions in fake16 mode, including both successful encodings and deliberate operand-validation failures.
- Configuration: four `RUN:` lines use `not llvm-mc`; wave32 and wave64 are both tested under `-real-true16`, with `-show-encoding` checks and separate stderr checks via `-filetype=null`. Prefixes distinguish `GFX11`, `W32`, `W64`, `W32-ERR`, and `W64-ERR`.
- Important symbols/patterns: covered binaries include arithmetic/logical ops (`v_add_*`, `v_sub_*`, `v_mul_*`, `v_min/max_*`, `v_and/or/xor/xnor_b32`, shifts), packed convert/mac ops (`v_cvt_pk_rtz_f16_f32`, `v_fmac_*`, `v_ldexp_f16`), and condition/carry forms (`v_add_co_ci_u32`, `v_sub_co_ci_u32`, `v_subrev_co_ci_u32`, `v_cndmask_b32`). Modifiers include source neg/abs, `mul:2`, `mul:4`, `div:2`, `clamp`, `fi`, and `dpp8`.
- Dependencies/integration role: this file specifically validates wavefront-size-sensitive operand rules for SGPR/VCC/TTMP carry or condition operands. In wave32, single-lane scalar names like `s6`, `vcc_lo`, `ttmp15` are accepted; in wave64, the paired forms `s[6:7]`, `vcc`, `ttmp[14:15]` are accepted instead.
- Risks/study notes: this is a good file for understanding assembler diagnostics boundaries, not just encodings. Because fake16 mode lacks explicit `.l`/`.h` spelling, it cannot test true16 `op_sel` behavior; compare directly against the non-fake16 companion for that.
