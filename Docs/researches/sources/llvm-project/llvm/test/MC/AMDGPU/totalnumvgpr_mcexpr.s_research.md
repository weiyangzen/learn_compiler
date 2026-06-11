# Research: sources/llvm-project/llvm/test/MC/AMDGPU/totalnumvgpr_mcexpr.s

Source group: `group-006900-d99ef589ccc9`
Grouped report: `Docs/researches/groups/group-006900-d99ef589ccc9_research.md`

## `sources/llvm-project/llvm/test/MC/AMDGPU/totalnumvgpr_mcexpr.s`
- Purpose: Tests `totalnumvgprs(agpr, vgpr)` MC expression evaluation on `gfx90a` and `gfx1010`.
- Important symbols/config: Shows plain VGPR counting on `GFX10` and AGPR-aware rounding/minimum behavior on `GFX90A`.
- Dependencies: MC expression evaluator with target-specific register accounting rules.
- Integration role: Validates symbolic resource computations used when assembling metadata or derived constants.
- Risks: AGPR rounding semantics are architecture-specific; errors can misstate occupancy-critical totals without affecting instruction encodings.
- Study notes: `totalnumvgprs(4,2) -> 8` on `gfx90a` is the important nontrivial rule.
