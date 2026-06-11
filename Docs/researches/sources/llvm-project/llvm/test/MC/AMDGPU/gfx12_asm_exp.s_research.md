# Research: sources/llvm-project/llvm/test/MC/AMDGPU/gfx12_asm_exp.s

Source group: `group-006813-6a24d0982314`
Grouped report: `Docs/researches/groups/group-006813-6a24d0982314_research.md`

## `sources/llvm-project/llvm/test/MC/AMDGPU/gfx12_asm_exp.s`
- Purpose: positive encoding tests for GFX12 `export` instruction forms and optional operand handling.
- Important symbols/config: validates `done`/`nodone` and `row_en`/`norow_en`, `off` channels, export targets (`mrt*`, `mrtz`, `pos*`, `prim`, `dual_src_blend0`), and accepts both comma and no-comma after the export target.
- Dependencies/integration: tests parser flexibility, pretty-printer normalization, and encoding of channel enable masks from `off` vs register operands.
- Risks: optional-operand defaults are easy to regress; syntax flexibility (comma omission) can conflict with parser refactors.
- Study notes: good reference for how export channel masks are inferred and how optional keywords affect the second byte of the encoding.
