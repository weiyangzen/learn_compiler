# Research: sources/llvm-project/llvm/test/MC/AMDGPU/gfx12_asm_ds_alias.s

Source group: `group-006813-6a24d0982314`
Grouped report: `Docs/researches/groups/group-006813-6a24d0982314_research.md`

## `sources/llvm-project/llvm/test/MC/AMDGPU/gfx12_asm_ds_alias.s`
- Purpose: focused alias normalization test for DS instruction synonyms on GFX12.
- Important symbols/config: checks that source aliases print as canonical mnemonics, e.g. `ds_max_f32` -> `ds_max_num_f32`, `ds_subrev_*` -> `ds_rsub_*`, `ds_bvh_stack_rtn_b32` -> `ds_bvh_stack_push4_pop1_rtn_b32`.
- Dependencies/integration: targets assembler pretty-printing and alias tables rather than raw opcode coverage.
- Risks: alias churn can break downstream tests that compare emitted assembly text even if encodings remain stable.
- Study notes: complementary to `gfx12_asm_ds.s`; use this file to see naming-policy changes, not opcode breadth.
