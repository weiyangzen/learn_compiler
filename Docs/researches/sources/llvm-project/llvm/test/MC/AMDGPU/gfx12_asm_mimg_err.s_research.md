# Research: sources/llvm-project/llvm/test/MC/AMDGPU/gfx12_asm_mimg_err.s

Source group: `group-006813-6a24d0982314`
Grouped report: `Docs/researches/groups/group-006813-6a24d0982314_research.md`

## `sources/llvm-project/llvm/test/MC/AMDGPU/gfx12_asm_mimg_err.s`
- Purpose: broad negative test suite for malformed GFX12 MIMG/image instructions.
- Important symbols/config: common failure themes are missing mandatory `dim:` operands and illegal `null` use as SRSRC/SSAMP; also covers many image sampling/atomic/store/load variants and BVH ray instructions.
- Dependencies/integration: stresses operand parser, resource/sampler operand-class validation, and instruction-specific mandatory-operand checks.
- Risks: this file is long and repetitive, so diagnosis quality matters more than breadth; a parser refactor could change which missing/invalid operand gets reported first.
- Study notes: the dominant rule exposed here is that image ops now strictly require `dim`, and `null` is forbidden where resource/sampler operands are required.
