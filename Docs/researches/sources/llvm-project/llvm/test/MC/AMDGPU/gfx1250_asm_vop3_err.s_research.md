# Research: sources/llvm-project/llvm/test/MC/AMDGPU/gfx1250_asm_vop3_err.s

Source group: `group-006808-ab5b618be385`
Grouped report: `Docs/researches/groups/group-006808-ab5b618be385_research.md`

## `sources/llvm-project/llvm/test/MC/AMDGPU/gfx1250_asm_vop3_err.s`
- Purpose: negative assembler tests for invalid VOP3/DPP usage on `gfx1250` and `gfx1251`, especially operand classes, unsupported DPP modes, and illegal modifiers.
- Configuration: both RUN lines use `not llvm-mc ... -filetype=null` with shared `GFX125X-ERR` checks plus target-specific `GFX1250-ERR` and `GFX1251-ERR`. The file checks not only error text but also caret column placement.
- Important symbols/features: invalid DPP attachment to wide or DP ALU instructions such as `v_fma_f64`, `v_div_*_f64`, `v_min/max_*64`, `v_mad_*64`, and `v_lshl_add_u64`; invalid `quad_perm` on instructions that only permit `row_share` on `gfx1251`; illegal modifiers like `clamp` on `v_ashr_pk_*`, illegal `mul`/`clamp` on `v_cvt_sr_{bf8,fp8}_f16`, out-of-range `scale_sel`/`byte_sel`, bad operand kinds for `v_cvt_scale_*`, and forbidden literals for `v_add_f64_e64`.
- Dependencies/integration role: exercises AMDGPU operand validators, target-feature gating, instruction-specific modifier constraints, and diagnostic selection logic. The split between `gfx1250` and `gfx1251` shows target-dependent parser semantics, not just shared syntax rejection.
- Risks/study notes: this file is brittle because it locks exact wording and source columns. The most informative pattern is the target split: `gfx1250` often reports generic invalid operands, while `gfx1251` sometimes recognizes the class and emits a narrower rule such as “DP ALU dpp only supports row_share.” If these diagnostics change, test updates may be required even when assembler behavior stays correct.
