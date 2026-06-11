# Research: sources/llvm-project/llvm/test/MC/AMDGPU/gfx11_asm_t16_err.s

Source group: `group-006770-20b9f68b9b0e`
Grouped report: `Docs/researches/groups/group-006770-20b9f68b9b0e_research.md`

## `sources/llvm-project/llvm/test/MC/AMDGPU/gfx11_asm_t16_err.s`
- Purpose: negative assembler test for true16 mode, expecting operand rejection rather than encoding.
- Important config: `not llvm-mc ... -mcpu=gfx1100 -mattr=+real-true16 ... -filetype=null` with `FileCheck` on stderr.
- Important symbols: `v_mov_b16 v0.l, a0.h`, `s0.h`, and `ttmp0.h` must all fail with `invalid operand for instruction`.
- Dependencies/integration: validates operand-class restrictions for 16-bit lane syntax under real true16 semantics, likely distinguishing valid VGPR half-lanes from AGPR/SGPR/TTMP half operands.
- Risks/study notes: diagnostic column numbers are part of the check, so parser tokenization changes can break this test even if rejection behavior stays correct.
