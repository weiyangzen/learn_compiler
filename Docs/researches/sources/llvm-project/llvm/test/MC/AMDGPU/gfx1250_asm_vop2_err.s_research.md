# Research: sources/llvm-project/llvm/test/MC/AMDGPU/gfx1250_asm_vop2_err.s

Source group: `group-006806-ed2951a839a0`
Grouped report: `Docs/researches/groups/group-006806-ed2951a839a0_research.md`

## `sources/llvm-project/llvm/test/MC/AMDGPU/gfx1250_asm_vop2_err.s`
Purpose: negative tests for VOP2 operand and modifier validation. Important checks cover invalid register tuple shapes (`v[1:2]`), illegal DPP-style suffixes on non-DPP instructions, invalid `clamp` on `v_mul_u64`, and illegal literal forms for `v_add_f64` including out-of-range immediates and explicit `lit64(...)` where not accepted. Dependencies are diagnostic text stability and operand-class validation in the assembler. Integration role: complements the large positive VOP2 file by pinning down what the parser must reject. Study note: these cases help distinguish “backend supports a value semantically” from “this syntax/encoding form is legal in this instruction format.”
