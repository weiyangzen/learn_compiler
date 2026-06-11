# Research: sources/llvm-project/llvm/test/MC/AMDGPU/gfx1150_asm_salu_float.s

Source group: `group-006760-ce75bbdc6756`
Grouped report: `Docs/researches/groups/group-006760-ce75bbdc6756_research.md`

## `sources/llvm-project/llvm/test/MC/AMDGPU/gfx1150_asm_salu_float.s`
Extensive positive encoding test for new gfx1150 SALU floating-point instructions: conversions, rounding ops, arithmetic, min/max, FMAC/FMA*K forms, packed conversions, and many `s_cmp_*_{f32,f16}` predicates. Important configuration is `llvm-mc -mcpu=gfx1150 -show-encoding`; important symbols are broad scalar operand coverage (`s*`, `vcc_*`, `ttmp*`, `m0`, `exec_*`, inline constants, literal immediates) and opcode-family consistency, making this file a primary study reference for scalar float ISA surface and operand encoding tables.
