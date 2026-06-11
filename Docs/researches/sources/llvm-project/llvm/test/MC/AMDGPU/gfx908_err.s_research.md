# Research: sources/llvm-project/llvm/test/MC/AMDGPU/gfx908_err.s

Source group: `group-006885-5ae6e486b7f7`
Grouped report: `Docs/researches/groups/group-006885-5ae6e486b7f7_research.md`

## `sources/llvm-project/llvm/test/MC/AMDGPU/gfx908_err.s`
- Purpose: exhaustive negative test for GFX908 packed-dot instructions, proving that `op_sel` / `op_sel_hi` are illegal for 4-bit and 8-bit packed dot families.
- Important configuration: `not llvm-mc -triple=amdgcn -mcpu=gfx908`; checks use prefix `GFX908`.
- Important symbols/cases: repeated invalid combinations for `v_dot4_i32_i8`, `v_dot4_u32_u8`, `v_dot4c_i32_i8`, `v_dot8_i32_i4`, `v_dot8_u32_u4`, `v_dot8c_i32_i4`, with and without `op_sel` and `op_sel_hi`.
- Dependencies: parser support for packed-dot modifiers and validator rules that reject them for these opcode families.
- Integration role: locks down a dense operand-policy matrix for matrix/dot instructions introduced around CDNA-era hardware.
- Risks: repetitive enumeration is expensive to maintain and easy to desynchronize from actual policy; failures give little semantic context beyond “not a valid operand.”
- Study notes: the repetition is intentional coverage, not noise; it documents that no bit-pattern combination of these selectors is accepted for these opcodes.
