# Research: sources/llvm-project/llvm/test/MC/AMDGPU/gfx1250_asm_vop1_dpp8.s

Source group: `group-006806-ed2951a839a0`
Grouped report: `Docs/researches/groups/group-006806-ed2951a839a0_research.md`

## `sources/llvm-project/llvm/test/MC/AMDGPU/gfx1250_asm_vop1_dpp8.s`
Purpose: real-true16 DPP8 coverage. Important symbols are the same `dpp8:[...]`/`fi` controls, but half-lane syntax is explicit for f16/bf16/conversion/packed ops, including `.h` cases. Dependencies are gfx1250 subtarget gating plus lane-aware DPP8 encoding. Integration role: validates that DPP8 transformations work on true16 lane operands and print back canonically. Study note: this file and the fake16 variant together define the syntax contract for DPP8 under both parser modes.
