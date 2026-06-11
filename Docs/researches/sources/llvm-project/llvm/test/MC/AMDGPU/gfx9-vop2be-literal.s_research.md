# Research: sources/llvm-project/llvm/test/MC/AMDGPU/gfx9-vop2be-literal.s

Source group: `group-006885-5ae6e486b7f7`
Grouped report: `Docs/researches/groups/group-006885-5ae6e486b7f7_research.md`

## `sources/llvm-project/llvm/test/MC/AMDGPU/gfx9-vop2be-literal.s`
- Purpose: tiny regression test for constant-bus restrictions on GFX9 VOP2b/e32-style operands.
- Important configuration: `not llvm-mc -triple=amdgcn -mcpu=gfx900`; `FileCheck` prefix `GFX9-ERR`.
- Important symbols/cases: `v_addc_co_u32_e32` and `v_cndmask_b32` both use literal constants in positions that violate constant-bus rules.
- Dependencies: AMDGPU operand legality checks inside `llvm-mc`; `FileCheck` validates the specific diagnostic `invalid operand (violates constant bus restrictions)`.
- Integration role: protects a narrow but important encoding rule that can be easy to regress when refactoring operand classes.
- Risks: very small file, so it only samples the rule and does not show boundary cases; if the backend changes terminology for the restriction, this test breaks immediately.
- Study notes: useful as a pointer that some literal rejections are not generic syntax errors but backend bus-usage constraints.
