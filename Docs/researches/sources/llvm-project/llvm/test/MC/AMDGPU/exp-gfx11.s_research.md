# Research: sources/llvm-project/llvm/test/MC/AMDGPU/exp-gfx11.s

Source group: `group-006755-35947b204b81`
Grouped report: `Docs/researches/groups/group-006755-35947b204b81_research.md`

## `sources/llvm-project/llvm/test/MC/AMDGPU/exp-gfx11.s`
Purpose: positive/negative test for GFX11 export additions and modifier changes. Important symbols are `dual_src_blend0`, `dual_src_blend1`, and `row_en` on `mrtz`; pre-GFX11 must reject the new targets and modifier usage. Dependencies are GFX11 export target tables and encoding bits for `done`/`row_en`. Integration role: captures the export ISA transition into RDNA3-era behavior. Risks/study notes: the pre-GFX11 failures are modifier-position sensitive, so this file also protects parser grammar, not just target enums.
