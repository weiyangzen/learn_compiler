# Research: sources/llvm-project/llvm/test/MC/AMDGPU/gfx1170_asm_vop3_from_vop1_dpp8.s

Source group: `group-006763-4f43ea746067`
Grouped report: `Docs/researches/groups/group-006763-4f43ea746067_research.md`

## `sources/llvm-project/llvm/test/MC/AMDGPU/gfx1170_asm_vop3_from_vop1_dpp8.s`
Purpose: real-true16 counterpart of the fake16 DPP8 VOP1 tests.

Important symbols/configuration: same `v_cvt_f32_{fp8,bf8}` and `byte_sel` coverage under `+real-true16`, with DPP8 lane selectors.

Dependencies/integration: checks that the real-true16 frontend still maps cleanly onto the same DPP8 instruction encodings.

Risks/study notes: mostly a parity regression guard; the value is in preventing feature-flag-specific printer drift.
