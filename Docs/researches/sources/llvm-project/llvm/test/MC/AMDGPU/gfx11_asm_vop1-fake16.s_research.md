# Research: sources/llvm-project/llvm/test/MC/AMDGPU/gfx11_asm_vop1-fake16.s

Source group: `group-006770-20b9f68b9b0e`
Grouped report: `Docs/researches/groups/group-006770-20b9f68b9b0e_research.md`

## `sources/llvm-project/llvm/test/MC/AMDGPU/gfx11_asm_vop1-fake16.s`
- Purpose: positive encoding test for selected VOP1 half-precision instructions when real true16 is disabled.
- Important config: runs with `-mattr=-real-true16,+wavefrontsize32` and `+wavefrontsize64`, showing these encodings are wavefront-size invariant.
- Important coverage: fake16 forms of `v_ceil_f16`, `v_exp_f16`, `v_floor_f16`, `v_log_f16`, `v_rcp_f16`, `v_rsq_f16`, `v_sqrt_f16`, with source classes spanning VGPRs, SGPRs, special regs (`exec_*`, `vcc_*`, `m0`, `ttmp15`, `null`, `src_scc`), inline literals, and one 32-bit control sample `v_floor_f32`.
- Dependencies/integration: exercises the compatibility path where f16 ops behave like regular 32-bit VGPR destinations rather than `.l/.h` lane-addressed true16 operands.
- Risks/study notes: useful contrast with `gfx11_asm_vop1.s`; the same mnemonic has materially different operand syntax and canonical printing depending on `real-true16`.
