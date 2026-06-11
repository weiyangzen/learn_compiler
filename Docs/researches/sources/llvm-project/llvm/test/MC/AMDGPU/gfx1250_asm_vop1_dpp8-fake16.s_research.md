# Research: sources/llvm-project/llvm/test/MC/AMDGPU/gfx1250_asm_vop1_dpp8-fake16.s

Source group: `group-006806-ed2951a839a0`
Grouped report: `Docs/researches/groups/group-006806-ed2951a839a0_research.md`

## `sources/llvm-project/llvm/test/MC/AMDGPU/gfx1250_asm_vop1_dpp8-fake16.s`
Purpose: DPP8 modifier coverage for the same new VOP1 family in fake16 mode. Important symbols are `dpp8:[...]` and optional `fi:1`, with examples using identity and broadcast-like lane maps. Dependencies are gfx1250-only opcode enablement and `_dpp` encodings distinct from DPP16. Integration role: protects the alternate DPP flavor’s parser/encoder path for the new instructions. Study note: compared with DPP16 tests, DPP8 is narrower but useful for spotting which instructions were wired into the shared DPP opcode machinery.
