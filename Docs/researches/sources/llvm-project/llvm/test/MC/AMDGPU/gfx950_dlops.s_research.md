# Research: sources/llvm-project/llvm/test/MC/AMDGPU/gfx950_dlops.s

Source group: `group-006887-718ff2702680`
Grouped report: `Docs/researches/groups/group-006887-718ff2702680_research.md`

## `sources/llvm-project/llvm/test/MC/AMDGPU/gfx950_dlops.s`
- Purpose: encoding test for `v_dot2_f32_bf16` on `gfx950`, focused on inline floating-point constants and accumulator source variants.
- Important symbols/configuration: only `GFX950` success path is checked; constants include the inline set `{-4,-2,-1,-0.5,0,0.15915494,0.5,1,2,4}` in different operand positions, plus SGPR/VGPR destinations for the accumulator source.
- Dependencies/integration: hits AMDGPU inline-constant recognition, DLOPs opcode encoding, and operand-position-specific constant handling.
- Risks/study notes: useful for verifying that the assembler maps special FP literals to compact encodings rather than generic literals; if constant folding tables change, these checks will move first.
