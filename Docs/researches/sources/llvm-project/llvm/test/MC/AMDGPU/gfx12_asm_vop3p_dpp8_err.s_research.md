# Research: sources/llvm-project/llvm/test/MC/AMDGPU/gfx12_asm_vop3p_dpp8_err.s

Source group: `group-006844-b43dfc6fb12c`
Grouped report: `Docs/researches/groups/group-006844-b43dfc6fb12c_research.md`

## `sources/llvm-project/llvm/test/MC/AMDGPU/gfx12_asm_vop3p_dpp8_err.s`
- Purpose: negative MC test for illegal operands and illegal modifier mixing in VOP3P DPP8 forms.
- Important configuration: same `not llvm-mc` + `FileCheck` pattern as other error suites.
- Important symbols/patterns: rejected SGPR/immediate operands in dot instructions; rejection of extra DPP16-style controls (`row_mask`) on DPP8 syntax.
- Dependencies: operand validator, DPP mode validator, and stable diagnostic formatting.
- Integration role: ensures DPP8-specific operand restrictions do not regress when DPP support is broadened elsewhere.
- Risks: focused on a few common misuse patterns; does not exhaustively test all malformed DPP8 arrays or feature bits.
- Study notes: this file is useful for understanding the boundary between DPP8 and DPP16 feature sets: `dpp8:[...]` cannot be combined with row-level controls.
