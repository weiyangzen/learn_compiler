# Research: sources/llvm-project/llvm/test/MC/AMDGPU/gfx10-vop2be-literal.s

Source group: `group-006756-34e2d4c87008`
Grouped report: `Docs/researches/groups/group-006756-34e2d4c87008_research.md`

## `sources/llvm-project/llvm/test/MC/AMDGPU/gfx10-vop2be-literal.s`
- Purpose: tiny regression test for VOP2BE literal handling on GFX10 E32 forms.
- Important symbols/config: only two instructions are checked, `v_add_co_ci_u32_e32` and `v_cndmask_b32`, both with literal `12345`; `RUN` uses `llvm-mc -show-encoding` and `FileCheck -check-prefix=GFX10`.
- Integration/risk/study notes: despite its size, this file is important because literal placement in compact encodings is easy to break when VOP2/VOP2BE parsers share code. It is a focused reference for how an inline literal expands an E32 form into an 8-byte encoded record.
