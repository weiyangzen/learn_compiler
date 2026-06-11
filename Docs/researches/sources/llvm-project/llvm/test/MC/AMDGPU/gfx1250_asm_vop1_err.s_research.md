# Research: sources/llvm-project/llvm/test/MC/AMDGPU/gfx1250_asm_vop1_err.s

Source group: `group-006806-ed2951a839a0`
Grouped report: `Docs/researches/groups/group-006806-ed2951a839a0_research.md`

## `sources/llvm-project/llvm/test/MC/AMDGPU/gfx1250_asm_vop1_err.s`
Purpose: negative tests for invalid modifiers on gfx1250 VOP1 additions. Important checks show that many new ops reject `clamp`, `mul:2`, or `div:2`, especially packed fp8/bf8 converters and bf16 transcendental-like ops. Dependencies are precise diagnostic matching from `llvm-mc`. Integration role: prevents accidental inheritance of generic VOP modifier support when new opcodes are registered. Study note: this file is effectively a whitelist boundary for modifier legality.
