# Research: sources/llvm-project/llvm/test/MC/AMDGPU/gfx1150_asm_features-fake16.s

Source group: `group-006760-ce75bbdc6756`
Grouped report: `Docs/researches/groups/group-006760-ce75bbdc6756_research.md`

## `sources/llvm-project/llvm/test/MC/AMDGPU/gfx1150_asm_features-fake16.s`
Feature-enable test for `gfx1150-1153` with `-real-true16`, focused on new allowance for VOP3 DPP `src1` to be an SGPR or inlinable constant. Key examples include `v_add3_u32_e64_dpp`, `v_cmp_*_e64_dpp`, `row_mirror`, `quad_perm`, and inline literals like `42` or `2.0`; it integrates as subtarget feature validation, and the main study point is how operand legality expands without involving true16 lane syntax.
