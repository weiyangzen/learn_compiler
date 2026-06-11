# Research: sources/llvm-project/llvm/test/MC/AMDGPU/hsa-sym-exprs-gfx11.s

Source group: `group-006895-0f6d8cbc5308`
Grouped report: `Docs/researches/groups/group-006895-0f6d8cbc5308_research.md`

## `sources/llvm-project/llvm/test/MC/AMDGPU/hsa-sym-exprs-gfx11.s`
- Purpose: gfx11 counterpart to the gfx10 symbolic-expression round-trip test.
- Important symbols/config: adds `.amdhsa_enable_private_segment` semantics in symbolic expressions and expected printed defaults like `.amdhsa_inst_pref_size 0`.
- Dependencies: gfx11 descriptor-field layout and symbolic fixup support.
- Integration role: validates that gfx11-specific field set and default printer behavior work with unresolved then resolved symbols.
- Risks/study notes: compare against gfx10 to see changed field inventory and encoded defaults, especially around private-segment enablement.
