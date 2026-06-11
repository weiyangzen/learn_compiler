# Research: sources/llvm-project/llvm/test/MC/AMDGPU/gfx11_asm_vop1_fake16_err.s

Source group: `group-006771-c4766e9032be`
Grouped report: `Docs/researches/groups/group-006771-c4766e9032be_research.md`

## `sources/llvm-project/llvm/test/MC/AMDGPU/gfx11_asm_vop1_fake16_err.s`
Purpose: negative test for invalid fake16 operand forms on GFX11 when `-real-true16` is active. It verifies assembler diagnostics rather than encodings.

Important configuration and syntax:
- Runs `not llvm-mc ... -filetype=null` with `-mattr=-real-true16` and both wavefront sizes.
- Uses `FileCheck --implicit-check-not=error:` to ensure only the expected diagnostics appear.
- Exercises invalid cases for fake16 `_e32` forms, including illegal destination/source registers (`v128`, `v199`, some `v255` cases) and illegal application of DPP modifiers to `_e32` instructions.
- Expected diagnostics distinguish mode/register legality (`operands are not valid for this GPU or mode`) from syntax/form misuse (`invalid operand for instruction`).

Dependencies and integration role:
- Depends on the AMDGPU assembler’s operand validation and diagnostic text stability.
- Complements the positive fake16 DPP8 file by proving the assembler rejects unsupported `_e32` and DPP/`quad_perm` combinations in this mode.

Risks and study notes:
- This file is sensitive to exact diagnostic wording; legitimate diagnostic improvements can require mass check updates.
- It is valuable for understanding mode boundaries: fake16 support is not just “same ops, different registers”; some register ranges and modifier combinations are explicitly disallowed.
- The split between “GPU or mode” errors and “invalid operand” errors suggests validation happens at multiple stages: operand legality first, modifier/form compatibility separately.
