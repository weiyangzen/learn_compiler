# Research: sources/llvm-project/llvm/test/MC/AMDGPU/gfx1170_asm_vop3_err.s

Source group: `group-006763-4f43ea746067`
Grouped report: `Docs/researches/groups/group-006763-4f43ea746067_research.md`

## `sources/llvm-project/llvm/test/MC/AMDGPU/gfx1170_asm_vop3_err.s`
Purpose: negative test for operand validation on GFX1170 VOP3 syntax.

Important symbols/configuration: `RUN: not llvm-mc ... | FileCheck`; the single case validates `byte_sel:4` is rejected for `v_cvt_sr_bf8_f32`, with the exact diagnostic `invalid byte_sel value.`

Dependencies/integration: tied to the AMDGPU assembler’s operand-range checking and diagnostic text stability.

Risks/study notes: narrow test, but useful because it pins an upper bound for `byte_sel`; if accepted ranges change, both parser behavior and diagnostics would need coordinated updates.
