# Research: sources/llvm-project/llvm/test/MC/AMDGPU/hsa-gfx12-v4.s

Source group: `group-006895-0f6d8cbc5308`
Grouped report: `Docs/researches/groups/group-006895-0f6d8cbc5308_research.md`

## `sources/llvm-project/llvm/test/MC/AMDGPU/hsa-gfx12-v4.s`
- Purpose: positive descriptor-emission test for `gfx1200` HSA code object v4, including ELF layout, relocations, descriptor bytes, builtins, and metadata printing.
- Important symbols/config: kernels `minimal`, `complete`, `special_sgpr`, `disabled_user_sgpr`; `.amdhsa_code_object_version 4`; `.foo` section checks `.amdgcn.gfx_generation_*` and `.amdgcn.next_free_*`.
- Dependencies: assembler, descriptor encoder, ELF symbol/relocation emission, metadata YAML printer, and builtin assembler symbols.
- Integration role: verifies gfx12 default omissions, full non-default directive set, SGPR granulation with reserved special SGPRs, and metadata round-trip.
- Risks/study notes: descriptor byte checks are ABI-sensitive; `special_sgpr` specifically documents how reserved SGPR usage affects encoded granules.
