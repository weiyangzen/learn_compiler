# Research: sources/llvm-project/llvm/test/MC/AMDGPU/gfx11_unsupported_e32.s

Source group: `group-006803-c1bcabf6bbeb`
Grouped report: `Docs/researches/groups/group-006803-c1bcabf6bbeb_research.md`

## `sources/llvm-project/llvm/test/MC/AMDGPU/gfx11_unsupported_e32.s`
Purpose: negative test for opcodes whose e32 encoding form is unavailable on GFX11.

Important symbols/configuration: covers `_e32` spellings such as `v_add_co_u32_e32`, `v_sub_co_u32_e32`, and fake16 integer/shift/min/max operations. Expected diagnostic is uniform: `e32 variant of this instruction is not supported`.

Dependencies/integration role: checks encoding-form gating in the assembler rather than full instruction support. This helps ensure the backend accepts only the legal presentation for a mnemonic on gfx1100.

Risks: small file but high signal; any relaxation in encoding selection or parser aliasing could accidentally permit these legacy compact forms.

Study notes: read alongside the DPP/E64/SDWA files as a matrix of “same logical opcode, different forbidden surface syntax.”
