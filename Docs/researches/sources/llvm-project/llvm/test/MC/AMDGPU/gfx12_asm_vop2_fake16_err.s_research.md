# Research: sources/llvm-project/llvm/test/MC/AMDGPU/gfx12_asm_vop2_fake16_err.s

Source group: `group-006826-c28dbb0037c8`
Grouped report: `Docs/researches/groups/group-006826-c28dbb0037c8_research.md`

## `sources/llvm-project/llvm/test/MC/AMDGPU/gfx12_asm_vop2_fake16_err.s`
- Purpose: negative coverage for fake16 mode operand restrictions, especially combinations that must not assemble as narrow VOP2/DPP forms.
- Important configuration: `gfx1200`, `-real-true16`, `-filetype=null`, with `FileCheck` asserting no unexpected extra errors.
- Important symbols/forms: failing cases span `_dpp`, `_e32`, and immediate forms such as `v_fmaak_f16_e32` / `v_fmamk_f16_e32`; most boundary failures use `v255` in destination or source positions.
- Dependencies: assembler operand validation and instruction-specific diagnostic wording.
- Integration role: guards the fake16 register-class/operand-limit rules before any promotion or encoding step is accepted.
- Risks and study notes: error text is not uniform across opcodes (`operands are not valid for this GPU or mode` vs `invalid operand for instruction`), so changes in validation layering can break this file without changing final legality.
