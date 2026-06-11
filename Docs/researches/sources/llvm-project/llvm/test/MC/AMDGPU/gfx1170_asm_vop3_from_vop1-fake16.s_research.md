# Research: sources/llvm-project/llvm/test/MC/AMDGPU/gfx1170_asm_vop3_from_vop1-fake16.s

Source group: `group-006763-4f43ea746067`
Grouped report: `Docs/researches/groups/group-006763-4f43ea746067_research.md`

## `sources/llvm-project/llvm/test/MC/AMDGPU/gfx1170_asm_vop3_from_vop1-fake16.s`
Purpose: positive test for VOP1-origin instructions emitted in VOP3/E64 form when `-mattr=-real-true16` is active.

Important symbols/configuration: uses `v_cvt_f32_{bf8,fp8}_e64` and `v_cvt_pk_f32_{bf8,fp8}_e64`; tests `byte_sel` and `op_sel:[1,0]`; checks source operand classes `s`, `v`, and integer literal `3`.

Dependencies/integration: depends on the fake16 mode changing operand spelling/availability without changing the encoded opcodes. It validates canonical E64 encoding for pseudo-VOP1 instructions before DPP variants are introduced.

Risks/study notes: this file is nearly mirrored by the `+real-true16` version; the main study point is that fake16 mode suppresses half-register spellings while still exercising the same base encodings.
