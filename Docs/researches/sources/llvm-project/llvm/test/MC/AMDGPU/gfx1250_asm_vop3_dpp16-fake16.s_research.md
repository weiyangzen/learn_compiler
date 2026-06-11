# Research: sources/llvm-project/llvm/test/MC/AMDGPU/gfx1250_asm_vop3_dpp16-fake16.s

Source group: `group-006807-2d071a2f4db9`
Grouped report: `Docs/researches/groups/group-006807-2d071a2f4db9_research.md`

## `sources/llvm-project/llvm/test/MC/AMDGPU/gfx1250_asm_vop3_dpp16-fake16.s`
Purpose: encoding and feature-gating tests for gfx1250 VOP3 instructions using DPP16 forms while still in fake16 mode. It also checks that older `gfx1200` rejects these instructions.

Important symbols/configuration: two `RUN` lines matter. One assembles for `gfx1250` with `-mattr=-real-true16`; the other intentionally assembles for `gfx1200` and checks `GFX12-ERR` diagnostics. The file stresses DPP16 controls such as `quad_perm`, `row_mirror`, `row_half_mirror`, `row_shl`, `row_shr`, `row_ror`, `row_share`, `row_xmask`, `row_mask`, `bank_mask`, `bound_ctrl`, and `fi`.

Dependencies: LLVM AMDGPU assembler support for DPP16 operand parsing and encoding, GPU feature gating by `mcpu`, FileCheck’s normal and strict-whitespace error matching, and opcode tables for DPP-capable VOP3 instructions.

Integration role: extends the base VOP3 coverage into lane-shuffle encodings and GPU availability checks. It verifies both positive gfx1250 encodings and negative gfx1200 diagnostics for instructions like `v_bitop3_*`, `v_add_*`, `v_cvt_pk_*`, `v_cvt_sr_pk_*`, `v_ashr_pk_*`, and fp8/bf8 conversions.

Risks: mixed positive and negative checks can become brittle if diagnostic wording changes. Some lines intentionally demonstrate parser restrictions in the gfx1200 path while still being valid on gfx1250, so test intent depends heavily on exact prefixes.

Study notes: this file is best read as “base VOP3 family + DPP16 transport.” In fake16 mode, half-lane behavior still comes from generic operands and `op_sel`, while DPP controls add the lane-routing metadata.
