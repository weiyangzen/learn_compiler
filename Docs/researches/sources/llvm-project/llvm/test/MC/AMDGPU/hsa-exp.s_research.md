# Research: sources/llvm-project/llvm/test/MC/AMDGPU/hsa-exp.s

Source group: `group-006895-0f6d8cbc5308`
Grouped report: `Docs/researches/groups/group-006895-0f6d8cbc5308_research.md`

## `sources/llvm-project/llvm/test/MC/AMDGPU/hsa-exp.s`
- Purpose: positive round-trip test for HSA kernel descriptor directives with arithmetic/conditional assembler expressions.
- Important symbols/config: `.if/.else/.endif`, `.set my_next_free_vgpr`, `.amdhsa_next_free_vgpr 1+(my_next_free_vgpr-1)`, `.amdhsa_next_free_sgpr my_sgpr/2+3`.
- Dependencies: generic assembler expression engine plus HSA kernel descriptor printer and ELF symbol/section emission.
- Integration role: confirms descriptor directives consume computed expressions and that asm re-emission prints fully normalized directive set including defaults.
- Risks/study notes: good example of default expansion in printed asm; blank line inside `.amdhsa_kernel` is also intentionally tolerated.
