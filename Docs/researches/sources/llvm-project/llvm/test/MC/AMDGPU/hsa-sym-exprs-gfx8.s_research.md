# Research: sources/llvm-project/llvm/test/MC/AMDGPU/hsa-sym-exprs-gfx8.s

Source group: `group-006895-0f6d8cbc5308`
Grouped report: `Docs/researches/groups/group-006895-0f6d8cbc5308_research.md`

## `sources/llvm-project/llvm/test/MC/AMDGPU/hsa-sym-exprs-gfx8.s`
- Purpose: gfx8 version of symbolic-expression round-trip coverage.
- Important symbols/config: nearly mirrors gfx7 but includes `.amdhsa_reserve_xnack_mask 1` in resolved output due to gfx8/xnack semantics.
- Dependencies: gfx8 descriptor packing and resource accounting.
- Integration role: pins behavior at the transition from gfx7 to gfx8, especially extra SGPR handling and xnack reservation.
- Risks/study notes: mostly differential coverage; best read alongside gfx7 to understand which defaults/features changed.
