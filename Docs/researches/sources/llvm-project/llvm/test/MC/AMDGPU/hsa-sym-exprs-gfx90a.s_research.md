# Research: sources/llvm-project/llvm/test/MC/AMDGPU/hsa-sym-exprs-gfx90a.s

Source group: `group-006895-0f6d8cbc5308`
Grouped report: `Docs/researches/groups/group-006895-0f6d8cbc5308_research.md`

## `sources/llvm-project/llvm/test/MC/AMDGPU/hsa-sym-exprs-gfx90a.s`
- Purpose: symbolic-expression round-trip test focused on gfx90a-only HSA directives.
- Important symbols/config: `.amdhsa_accum_offset 4`, `.amdhsa_tg_split`, and symbolic booleans for clamp/IEEE/fp16/reserve fields.
- Dependencies: gfx90a descriptor encoder/printer and symbolic evaluator for accum-offset-aware descriptors.
- Integration role: validates newer matrix-accumulator-era descriptor fields and defaults under symbolic resolution.
- Risks/study notes: much smaller field set than other symbolic files because gfx90a path has different mandatory/default behaviors; useful for `accum_offset` and `tg_split` specifically.
