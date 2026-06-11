# Research: sources/llvm-project/llvm/test/MC/AMDGPU/gfx1170_asm_vop3_from_vop1_dpp16.s

Source group: `group-006763-4f43ea746067`
Grouped report: `Docs/researches/groups/group-006763-4f43ea746067_research.md`

## `sources/llvm-project/llvm/test/MC/AMDGPU/gfx1170_asm_vop3_from_vop1_dpp16.s`
Purpose: real-true16 counterpart of the previous file.

Important symbols/configuration: identical DPP16 feature coverage for `v_cvt_f32_{fp8,bf8}` and their E64 forms, under `-mattr=+real-true16`.

Dependencies/integration: ensures true16 mode does not perturb DPP16 encodings for these VOP1-derived ops.

Risks/study notes: mostly parity validation; the absence of `.h` forms here means this file is primarily about DPP transport, not half-lane syntax differences.
