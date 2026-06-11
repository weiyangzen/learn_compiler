# Research: sources/llvm-project/llvm/test/MC/AMDGPU/flat-gfx10.s

Source group: `group-006755-35947b204b81`
Grouped report: `Docs/researches/groups/group-006755-35947b204b81_research.md`

## `sources/llvm-project/llvm/test/MC/AMDGPU/flat-gfx10.s`
Purpose: positive/negative test for GFX10 flat memory syntax and encodings. Important coverage includes 11-bit unsigned `offset`, legality of `glc/slc/dlc`, `flat_atomic_cmpswap` forms with/without return destination, and D16 flat load/store variants. Dependencies are GFX10 flat/global address encoding, cache-modifier validation, operand grammar for address sources, and exact opcode bytes. Integration role: serves as the GFX10-specific contract for flat memory instructions after address-format and modifier-rule changes. Risks/study notes: `flat_atomic_cmpswap` has asymmetric `glc` requirements depending on whether a return VGPR is present; that subtle rule is enforced heavily here.
