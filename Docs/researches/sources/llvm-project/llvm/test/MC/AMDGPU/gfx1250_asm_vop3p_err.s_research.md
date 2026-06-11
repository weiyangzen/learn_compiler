# Research: sources/llvm-project/llvm/test/MC/AMDGPU/gfx1250_asm_vop3p_err.s

Source group: `group-006811-9788ec7b4e05`
Grouped report: `Docs/researches/groups/group-006811-9788ec7b4e05_research.md`

## `sources/llvm-project/llvm/test/MC/AMDGPU/gfx1250_asm_vop3p_err.s`
- Purpose: negative MC test for operand-validation errors on gfx1250 VOP3P packed FP32 instructions.
- Important configuration: only a failing `not llvm-mc ... -mcpu=gfx1250 -filetype=null` run, checked with `GFX12-ERR`.
- Important symbols: invalid uses of `s[0:1]`, `exec`, and similar scalar sources with `v_pk_fma_f32`, `v_pk_mul_f32`, and `v_pk_add_f32`, both with and without explicit `op_sel`/`op_sel_hi`. Expected diagnostic is consistently `error: invalid op_sel operand`, sometimes at column 1 and sometimes at the modifier site.
- Dependencies: operand-class validation and diagnostic location reporting in the AMDGPU assembler parser.
- Integration role: guards the rule that these packed FP32 forms reject certain scalar/exec operands when op-select semantics would be invalid, preventing silent acceptance of bad encodings.
- Risks: diagnostics are string- and column-sensitive; only FP32 packed forms are covered here, so equivalent BF16 or other VOP3P validation is not exercised in this file.
- Study notes: this file is useful for understanding that some operand illegality is surfaced as an `op_sel` validation failure rather than a generic register-class error.
