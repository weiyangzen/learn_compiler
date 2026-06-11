# Research: sources/llvm-project/llvm/test/MC/AMDGPU/exp-gfx10.s

Source group: `group-006755-35947b204b81`
Grouped report: `Docs/researches/groups/group-006755-35947b204b81_research.md`

## `sources/llvm-project/llvm/test/MC/AMDGPU/exp-gfx10.s`
Purpose: positive/negative test for export targets newly supported on GFX10+ (`pos4`, `prim`). Important symbols are `exp pos4` and `exp prim` variants with partial `off` operands; older SI/VI targets must reject them. Dependencies are export target feature gating and encoding emission. Integration role: isolates the exact generation where these target enums entered the ISA. Risks/study notes: small targeted file; good reference for minimal GFX10 export delta.
