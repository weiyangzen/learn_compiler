# Research: sources/llvm-project/llvm/test/MC/AMDGPU/vop2-err.s

Source group: `group-006900-d99ef589ccc9`
Grouped report: `Docs/researches/groups/group-006900-d99ef589ccc9_research.md`

## `sources/llvm-project/llvm/test/MC/AMDGPU/vop2-err.s`
- Purpose: Negative tests for VOP2 operand legality, mainly around carry-in/carry-out forms and literal support.
- Important symbols/config: Invalid uses of `v_add_i32`, `v_addc_u32`, `v_cndmask_b32`, and `v_mul_i32_i24` probe wrong SGPR tuple types, illegal literals, and unsupported literal positions.
- Dependencies: VOP2 operand validator and form-specific literal rules.
- Integration role: Keeps strict separation between `e32` and `e64` operand capabilities and protects special carry operand handling.
- Risks: Generic operand normalization can accidentally make tuple SGPRs or literals appear legal where instruction encodings cannot represent them.
- Study notes: The distinction between “invalid operand” and “literal operands are not supported” is intentional and worth preserving.
