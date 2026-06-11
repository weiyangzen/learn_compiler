# Research: sources/llvm-project/llvm/test/MC/AMDGPU/gfx1170_unsupported.s

Source group: `group-006764-d896ef9cbf57`
Grouped report: `Docs/researches/groups/group-006764-d896ef9cbf57_research.md`

## `sources/llvm-project/llvm/test/MC/AMDGPU/gfx1170_unsupported.s`
- Purpose: negative support test for instructions absent on GFX1170.
- Configuration: single negative `llvm-mc` run on `-mcpu=gfx1170`, with `FileCheck` ensuring the specific “instruction not supported on this GPU” diagnostic.
- Important symbols: `v_dot2c_f32_f16`, `v_dot2acc_f32_f16`.
- Dependencies/integration: exercises target feature gating rather than encoding. It ensures mnemonic recognition exists but is disabled for this GPU.
- Risks covered: accidental enablement of older dot-product instructions on GFX1170, or diagnostic regressions that change a support error into a generic parse failure.
- Study notes: minimal file, but high value for backend feature matrices because it nails down per-GPU instruction availability.
