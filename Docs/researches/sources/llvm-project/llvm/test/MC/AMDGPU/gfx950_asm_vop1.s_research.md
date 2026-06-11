# Research: sources/llvm-project/llvm/test/MC/AMDGPU/gfx950_asm_vop1.s

Source group: `group-006887-718ff2702680`
Grouped report: `Docs/researches/groups/group-006887-718ff2702680_research.md`

## `sources/llvm-project/llvm/test/MC/AMDGPU/gfx950_asm_vop1.s`
- Purpose: MC assembler test for new `gfx950` VOP1 forms, mainly `v_cvt_f32_bf16` and `v_prng_b32`, with exact emitted encodings and cross-GPU rejection on `gfx942`.
- Important symbols/configuration: `RUN` lines drive `llvm-mc` with `-triple=amdgcn -mcpu=gfx950` and negative coverage with `-mcpu=gfx942`; `GFX950` and `GFX942-ERR` prefixes bind success vs unsupported-instruction diagnostics.
- Dependencies/integration: depends on LLVM MC AMDGPU parser/encoder plus `FileCheck`; exercises operand classes including literals, inline immediates, SGPR/VGPR/system regs (`exec_hi`, `m0`, `src_scc`, `ttmp15`) and E32 vs E64 spellings/modifiers (`clamp`, `mul:2`, `div:2`, abs/neg).
- Risks/study notes: high value as regression coverage for opcode availability gating and operand lowering; notable that some cases deliberately force E64 due to source modifiers, so a backend change in modifier legality or inline-constant tables would break many checks.
