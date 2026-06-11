# Research: sources/llvm-project/llvm/test/MC/AMDGPU/gfx1170_asm_vopd.s

Source group: `group-006763-4f43ea746067`
Grouped report: `Docs/researches/groups/group-006763-4f43ea746067_research.md`

## `sources/llvm-project/llvm/test/MC/AMDGPU/gfx1170_asm_vopd.s`
Purpose: positive coverage for GFX1170 VOPD dual-issue instructions under `+wavefrontsize32`, with round-trip checks.

Important symbols/configuration: `RUN` line requires `-mattr=+wavefrontsize32`. The file pairs `v_dual_max_num_f32` or `v_dual_min_num_f32` with `v_dual_mov_b32` using `::`, across VGPR, SGPR, special-register, inline-literal, and full-literal operands.

Dependencies/integration: depends on VOPD packet encoding, operand packing order across the two sub-ops, and special register/immediate handling. `%extract-encodings` round-trip matters because canonical printing must preserve the dual-op structure.

Risks/study notes: the main complexity is cross-packet operand placement rather than per-op arithmetic modifiers. This file is useful for understanding how dual instructions share one encoding while still allowing literals and special registers on either side.
