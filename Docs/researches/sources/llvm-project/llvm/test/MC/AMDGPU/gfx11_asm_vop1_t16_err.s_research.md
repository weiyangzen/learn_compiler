# Research: sources/llvm-project/llvm/test/MC/AMDGPU/gfx11_asm_vop1_t16_err.s

Source group: `group-006772-2e995c83f6ba`
Grouped report: `Docs/researches/groups/group-006772-2e995c83f6ba_research.md`

## `sources/llvm-project/llvm/test/MC/AMDGPU/gfx11_asm_vop1_t16_err.s`

- Purpose: negative assembler coverage for GFX11 true16 mode. Both `RUN` lines use `not llvm-mc` with `-mattr=+real-true16` under `+wavefrontsize32` and `+wavefrontsize64`, so every sample must fail and emit the expected diagnostic.
- Important symbols/configuration: explicit `_e32` spellings dominate (`v_ceil_f16_e32`, `v_cos_f16_e32`, `v_cvt_*_e32`, `v_swap_b16_e32`, etc.). Checks distinguish two diagnostic classes: `operands are not valid for this GPU or mode` for unsupported instruction/mode combinations, and `invalid operand for instruction` for bad operand forms such as `.h`/`.l` subregisters, illegal DPP modifiers, or malformed vector slice syntax.
- Coverage shape: the matrix probes invalid half-register operands (`v128.h`, `v255.l`, `v1.h`), invalid DPP-on-E32 combinations, invalid packed/vector-slice spellings (`v[5:5].s`, `v[6:7].l`), unsupported immediate/vector cases for specific mnemonics, and special `v_swap_b16_e32` restrictions around immediates, SGPRs, and destination subregisters.
- Dependencies/integration role: this file exercises AMDGPU MC parser validation and feature gating rather than encoding. It complements the fake16 promotion test by proving that once real true16 is enabled, these E32/partial-register forms are rejected instead of silently promoted or accepted.
- Risks and study notes: checks are line-number anchored (`:[[@LINE-1]]`) and depend on exact diagnostic wording, so bulk edits or wording changes will create wide churn. The useful study pattern is to separate failures caused by mode legality from failures caused by operand syntax; that distinction documents the assembler’s validation boundaries for true16 VOP1 instructions on GFX11.
