# Research: sources/llvm-project/llvm/test/MC/AMDGPU/hsa-sym-exprs-gfx7.s

Source group: `group-006895-0f6d8cbc5308`
Grouped report: `Docs/researches/groups/group-006895-0f6d8cbc5308_research.md`

## `sources/llvm-project/llvm/test/MC/AMDGPU/hsa-sym-exprs-gfx7.s`
- Purpose: gfx7 symbolic-expression round-trip test for older HSA descriptor format.
- Important symbols/config: uses classic fields like `.amdhsa_reserve_flat_scratch` and expects printed formulas with `extrasgprs(...)` in SGPR granulation.
- Dependencies: pre-gfx9 descriptor accounting, symbolic evaluator, and printer.
- Integration role: guards legacy expression-resolution path and older descriptor packing rules.
- Risks/study notes: valuable contrast with gfx10+ because many defaults are implicit and resource-granulation math differs materially.
