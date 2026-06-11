# Research: sources/llvm-project/llvm/test/MC/AMDGPU/gfx11_asm_vop3_dpp16_from_vop1.s

Source group: `group-006778-b286c4f3e907`
Grouped report: `Docs/researches/groups/group-006778-b286c4f3e907_research.md`

## `sources/llvm-project/llvm/test/MC/AMDGPU/gfx11_asm_vop3_dpp16_from_vop1.s`
- Purpose: large GFX11 assembler golden test covering many VOP1-derived instructions promoted to `*_e64_dpp`, including integer, float, conversion, transcendental, bit-manipulation, move-relative, and pack/saturate operations.
- Configuration: `llvm-mc -triple=amdgcn -mcpu=gfx1100 -mattr=+real-true16,+wavefrontsize32 -show-encoding`, checked with `FileCheck` under `GFX11`. Assertions are auto-generated (`--unique --version 5`).
- Important symbols: broad opcode matrix including `v_bfrev_b32`, `v_cls`, `v_clz`, `v_ctz`, many `v_cvt_*`, `v_mov*`, `v_not_*`, `v_rcp*`, `v_rsq*`, `v_sin*`, `v_cos*`, `v_sqrt*`, `v_log*`, `v_exp*`, `v_floor*`, `v_trunc*`, `v_fract*`, `v_frexp_*`, `v_sat_pk_u8_i16`. Real true16 behavior is explicit via `.l/.h` operands and canonical `op_sel:[...]` printing on half-lane cases.
- Dependencies and integration role: backend MC test for AMDGPU assembly parsing, canonicalization, and byte encoding. It also verifies alias/canonical-name behavior visible in checks, such as `v_cvt_flr_i32_f32` printing as `v_cvt_floor_i32_f32`, `v_cvt_rpi_i32_f32` as `v_cvt_nearest_i32_f32`, and `v_ffbh*`/`v_ffbl*` mapping to canonical `v_cls`/`v_clz`/`v_ctz` spellings.
- Risks: the file is huge and repetitive, so missing categories or accidental generator drift can be hard to spot by inspection; it still only covers wave32 and golden encodings, not semantic correctness or negative parsing cases; canonical-name/printer changes would cause very wide check churn.
- Study notes: this is the companion to the fake16 file and the best place to study true16 lane selection. `.h` destinations/sources trigger `op_sel` bits in the checked output, while default DPP forms again print `row_mask:0xf bank_mask:0xf` and omit some zero/default fields. Comparing matching half-precision cases across the two files shows exactly what `+real-true16` changes in the assembler surface syntax.
