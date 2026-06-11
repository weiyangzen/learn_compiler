# Research: sources/llvm-project/llvm/test/MC/AMDGPU/bf16_imm-fake16.s

Source group: `group-006754-1bb56b82b8cf`
Grouped report: `Docs/researches/groups/group-006754-1bb56b82b8cf_research.md`

## `sources/llvm-project/llvm/test/MC/AMDGPU/bf16_imm-fake16.s`
Purpose: checks BF16 literal/immediate handling when `-real-true16`, including canonicalization of non-exact literals.
Important symbols/configuration: gfx1100/gfx1200, `v_dot2_bf16_bf16`, `v_dot2_f32_bf16`; tests inline literals, encoded hex literal `0x3e22`, and 32-bit literal spill forms.
Dependencies/integration: assembler literal classification for fake-16 mode and printer canonicalization to BF16-meaningful values.
Risks/study notes: the `0.15915494` cases show semantic rounding to representable BF16 inline constants.
