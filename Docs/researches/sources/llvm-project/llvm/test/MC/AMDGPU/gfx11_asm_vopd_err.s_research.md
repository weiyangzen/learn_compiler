# Research: sources/llvm-project/llvm/test/MC/AMDGPU/gfx11_asm_vopd_err.s

Source group: `group-006803-c1bcabf6bbeb`
Grouped report: `Docs/researches/groups/group-006803-c1bcabf6bbeb_research.md`

## `sources/llvm-project/llvm/test/MC/AMDGPU/gfx11_asm_vopd_err.s`
Purpose: negative MC test for GFX11 VOPD parsing/validation. `llvm-mc -triple=amdgcn -mcpu=gfx1100` is expected to fail, and `FileCheck` verifies exact diagnostics and caret locations.

Important symbols/configuration: exercises `v_dual_*` forms such as `v_dual_fmamk_f32`, `v_dual_fmaak_f32`, `v_dual_cndmask_b32`, `v_dual_mov_b32`. The test encodes multiple rule families: only one unique literal across the paired instruction, KImm operands count as literals, constant-bus limit of at most two scalar sources including implicit `vcc`, even/odd destination pairing, VGPR bank separation for `src0/src1/src2`, and malformed `::` VOPD syntax.

Dependencies/integration role: depends on LLVM MC’s AMDGPU assembler, diagnostic emitter, and `FileCheck` matching. This is a regression net for assembler-side legality checks rather than encoding generation.

Risks: very sensitive to diagnostic wording, operand-classification rules, and caret-position changes. Duplicate scenarios intentionally pin down “which literal gets blamed,” so seemingly harmless parser refactors can break this file.

Study notes: useful as a compact spec for GFX11 VOPD restrictions. The repeated “same rule, different operand location” cases show that validation is cross-instruction and position-aware, not just per operand slot.
