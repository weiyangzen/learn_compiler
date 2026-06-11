# Research: sources/llvm-project/llvm/test/MC/AMDGPU/gfx11_asm_vop2_err.s

Source group: `group-006775-69f70d96afa7`
Grouped report: `Docs/researches/groups/group-006775-69f70d96afa7_research.md`

## `sources/llvm-project/llvm/test/MC/AMDGPU/gfx11_asm_vop2_err.s`
Purpose: same literal-operand diagnostic coverage as the fake16 file, but for `+real-true16`.
Important configuration: `gfx1100`, `+real-true16`, null output, `FileCheck` on diagnostics only.
Important symbols/patterns: `v_fmaak_f16` and `v_fmamk_f16` use `.l` true16 operands, while `f32` forms remain unchanged; all cases expect the same “one unique literal” error.
Dependencies: relies on true16 operand parsing and stable diagnostic column locations.
Integration role: ensures the literal restriction is enforced consistently across both real-true16 and non-true16 operand models.
Risks/study notes: the only material delta from the fake16 file is operand spelling and resulting error column offsets, so this file mainly guards mode-sensitive parsing paths.
