# Research: sources/llvm-project/llvm/test/MC/AMDGPU/vop3-errs.s

Source group: `group-006900-d99ef589ccc9`
Grouped report: `Docs/researches/groups/group-006900-d99ef589ccc9_research.md`

## `sources/llvm-project/llvm/test/MC/AMDGPU/vop3-errs.s`
- Purpose: Negative tests for VOP3 operand counts, unsupported literals, unsupported instructions, invalid modifiers, interpolation e64 misuse, and `ABS` bans in VOP3B.
- Important symbols/config: Covers `v_div_scale_*`, `v_mqsad_u32_u8`, compare `mul:` modifiers, interpolation e64 variants, and VOP3B restrictions on `ABS`.
- Dependencies: VOP3 parser/validator, modifier handling, target feature gating.
- Integration role: Protects complex VOP3 front-end rules that differ from VOP1/VOP2, especially for multi-source and comparison instructions.
- Risks: Modifier validation and interpolation-form gating are easy to regress when sharing parser code across instruction families.
- Study notes: The `mul:` diagnostics show that not all VOP3 instructions accept the same modifier space.
