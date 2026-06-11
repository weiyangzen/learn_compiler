# Research: sources/llvm-project/llvm/test/MC/AMDGPU/vintrp-e64-err.s

Source group: `group-006900-d99ef589ccc9`
Grouped report: `Docs/researches/groups/group-006900-d99ef589ccc9_research.md`

## `sources/llvm-project/llvm/test/MC/AMDGPU/vintrp-e64-err.s`
- Purpose: Negative tests for invalid operands on interpolation `e64` forms.
- Important symbols/config: Rejects scalar/immediate operands where VGPRs are required in `v_interp_p1_*`, `p1ll`, `p1lv`, and `p2` forms.
- Dependencies: Operand-class validation for interpolation instructions across `tonga`, `gfx900`, `gfx1010`.
- Integration role: Ensures stricter e64 operand typing for interpolation ops, which have unusual operand roles.
- Risks: If parser coercion widens accepted operand classes, illegal scalar/literal forms may start assembling silently.
- Study notes: The file is specifically about operand kinds, not attribute/channel syntax.
