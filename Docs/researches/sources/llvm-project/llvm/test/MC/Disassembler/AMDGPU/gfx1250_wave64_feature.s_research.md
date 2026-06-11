# Research: sources/llvm-project/llvm/test/MC/Disassembler/AMDGPU/gfx1250_wave64_feature.s

Source group: `group-006912-7917a35bf882`
Grouped report: `Docs/researches/groups/group-006912-7917a35bf882_research.md`

## `sources/llvm-project/llvm/test/MC/Disassembler/AMDGPU/gfx1250_wave64_feature.s`
Purpose: regression that disassembling wave64-flagged encodings on a wave32-only `gfx1250` target does not assert. Important instructions are `v_add_f64_e32`, `v_cmp_eq_u32_e64`, `v_cndmask_b32_e64`; integration is AMDGPU disassembler feature tolerance, with risk around unsupported-mode assertion paths.
