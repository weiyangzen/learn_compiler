# Research: sources/llvm-project/llvm/test/MC/AMDGPU/gfx11_asm_opsel_err.s

Source group: `group-006768-65ed762be8ae`
Grouped report: `Docs/researches/groups/group-006768-65ed762be8ae_research.md`

## `sources/llvm-project/llvm/test/MC/AMDGPU/gfx11_asm_opsel_err.s`
- Purpose: targeted negative test for GFX11 `op_sel` consistency with 16-bit VGPR lane suffixes.
- Important symbols/configuration: both `RUN:` lines enable `+real-true16` and cover `wavefrontsize32` and `wavefrontsize64`, so the failure is independent of wavefront size.
- Coverage: two `v_add_f16` cases check both mismatch directions: `.h/.l` suffixes disagreeing with `op_sel:[...]` bits on source operands.
- Dependencies/integration role: exercises operand-parsing/validation logic for mixed syntax paths in the AMDGPU assembler.
- Risks: narrow test surface, but intentionally so; if future syntax rules broaden, the exact diagnostic wording may need regeneration.
- Study notes: the invariant is simple: operand-half suffix selection and `op_sel` bits must encode the same half choice.
