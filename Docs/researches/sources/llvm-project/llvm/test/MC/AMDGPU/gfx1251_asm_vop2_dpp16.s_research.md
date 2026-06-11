# Research: sources/llvm-project/llvm/test/MC/AMDGPU/gfx1251_asm_vop2_dpp16.s

Source group: `group-006813-6a24d0982314`
Grouped report: `Docs/researches/groups/group-006813-6a24d0982314_research.md`

## `sources/llvm-project/llvm/test/MC/AMDGPU/gfx1251_asm_vop2_dpp16.s`
- Purpose: positive MC test for new `gfx1251` VOP2/VOP2-like DPP16 assembly forms, plus negative gating on `gfx1250`.
- Important symbols/config: `// RUN:` uses `llvm-mc -mcpu=gfx1251 -show-encoding` and `not llvm-mc -mcpu=gfx1250`; `GFX1251` checks normalized mnemonics like `_dpp`; operands exercise `row_share`, `row_mask`, `bank_mask`, and optional `fi`.
- Dependencies/integration: depends on the AMDGPU assembler/parser and encoder, and on FileCheck line-sensitive diagnostics. Covers 64-bit integer and f64 ops (`v_add_nc_u64`, `v_sub_nc_u64`, `v_fmac_f64`, `v_add_f64`, `v_mul_f64`, `v_{max,min}_num_f64`, `v_lshlrev_b64`).
- Risks: tightly couples tests to exact encoding bytes and diagnostic locations; defaults like implied `row_mask:0xf bank_mask:0xf` are easy to regress silently if parser defaults change.
- Study notes: this file shows the accepted DPP16 shape for DP ALU class on `gfx1251`: `row_share` is the primary lane-control knob, with explicit examples for custom masks and `fi`.
