# Research: sources/llvm-project/llvm/test/MC/AMDGPU/gfx11_asm_vop3_err.s

Source group: `group-006787-452041a7b881`
Grouped report: `Docs/researches/groups/group-006787-452041a7b881_research.md`

## `sources/llvm-project/llvm/test/MC/AMDGPU/gfx11_asm_vop3_err.s`

- Purpose: negative MC test for invalid `op_sel` usage on `v_permlane16_b32` and `v_permlanex16_b32` on GFX11.
- Important symbols/configuration: both `RUN` lines use `not llvm-mc` for wave32 and wave64, with `-filetype=null`, and `FileCheck` asserts exact diagnostic text plus source column numbers.
- Covered failures: `v_permlane16_b32 ... op_sel:[0, 0, 0, 1]` and `v_permlanex16_b32 ... op_sel:[0, 0, 1, 0]` must both produce `error: invalid op_sel operand`.
- Dependencies/integration: depends on stable parser validation and diagnostic formatting in the AMDGPU MC layer; `--implicit-check-not=error:` ensures only the intended errors appear.
- Risks: very narrow scope, so it only protects these two illegal forms; column-number checks are brittle but intentional because they pin user-facing diagnostics.
- Study notes: this file is mainly about assembler operand validation, not encoding. The exact bad `op_sel` shapes here imply these instructions accept stricter `op_sel` layouts than generic VOP3 forms.
