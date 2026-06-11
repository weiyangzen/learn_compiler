# Research: sources/llvm-project/llvm/test/MC/AMDGPU/vop3-gfx10.s

Source group: `group-006900-d99ef589ccc9`
Grouped report: `Docs/researches/groups/group-006900-d99ef589ccc9_research.md`

## `sources/llvm-project/llvm/test/MC/AMDGPU/vop3-gfx10.s`
- Purpose: GFX10-specific positive tests for `v_mad_i16` with half-precision inline/literal constants.
- Important symbols/config: Shows inline encoding for `-4.0`/`4.0` and literal encoding for `0x4400`/`0xc400`.
- Dependencies: GFX10 VOP3 table and immediate handling for half-precision integer MAD.
- Integration role: Regression guard for a newer instruction whose operand typing mixes integer semantics with half-like literal encoding.
- Risks: Immediate classification between inline constants and full literals is easy to mis-handle here.
- Study notes: Small file, but useful for observing how fp16-looking constants are accepted by an integer-named instruction.
