# Research: sources/llvm-project/llvm/test/MC/AMDGPU/gfx950_asm_vop3.s

Source group: `group-006887-718ff2702680`
Grouped report: `Docs/researches/groups/group-006887-718ff2702680_research.md`

## `sources/llvm-project/llvm/test/MC/AMDGPU/gfx950_asm_vop3.s`
- Purpose: tests several `gfx950`-only VOP3 instructions and rejects them on `gfx906`, `gfx942`, and `gfx1200`.
- Important symbols/configuration: instructions under test are `v_ashr_pk_i8_i32`, `v_ashr_pk_u8_i32`, `v_bitop3_b16`, `v_bitop3_b32`, and `v_cvt_pk_bf16_f32`; operands cover SGPR/VGPR/immediates, `op_sel`, and `bitop3:` immediate canonicalization (`161` printed as `0xa1`).
- Dependencies/integration: exercises parser rules for packed integer ops, ternary bitop encoding, packed BF16 conversion, and GPU feature tables used by instruction selection in the assembler.
- Risks/study notes: this file mixes support gating with encoding validation, so failures can mean either opcode-table drift or operand-constraint drift; the constant-bus and literal handling around VOP3-style operands are especially worth tracing when debugging.
