# Research: sources/llvm-project/llvm/test/MC/AMDGPU/vop1-gfx9-err.s

Source group: `group-006900-d99ef589ccc9`
Grouped report: `Docs/researches/groups/group-006900-d99ef589ccc9_research.md`

## `sources/llvm-project/llvm/test/MC/AMDGPU/vop1-gfx9-err.s`
- Purpose: Negative tests around GFX9-only `v_swap_b32`.
- Important symbols/config: Rejects invalid immediates/SGPRs, wrong operand counts, unsupported `e64` spelling, and the pseudo `v_swap_codegen_pseudo_b32`.
- Dependencies: GFX9 instruction table and operand validator.
- Integration role: Protects a small but nonstandard VOP1 instruction whose accepted syntax is narrower than many other VOP ops.
- Risks: Because `v_swap_b32` is single-generation and unusual, it is easy for parser aliases or generic VOP1 logic to accept too much.
- Study notes: The file also documents that `v_swap_b32` has no `e64` form even though many VOP instructions do.
