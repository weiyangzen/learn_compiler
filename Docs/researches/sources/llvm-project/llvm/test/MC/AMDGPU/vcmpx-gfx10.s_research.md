# Research: sources/llvm-project/llvm/test/MC/AMDGPU/vcmpx-gfx10.s

Source group: `group-006900-d99ef589ccc9`
Grouped report: `Docs/researches/groups/group-006900-d99ef589ccc9_research.md`

## `sources/llvm-project/llvm/test/MC/AMDGPU/vcmpx-gfx10.s`
- Purpose: GFX10-specific checks for `v_cmpx_*` forms across `e32`, `e64`, `sdwa`, modifiers, and literal/immediate operands.
- Important symbols/config: Shows canonical opcode selection for `class`, `f16 sdwa`, `f32` with `clamp`, and `u32` compare forms.
- Dependencies: GFX10 VOPC/VOP3 encoding tables, SDWA parser, modifier handling.
- Integration role: Verifies that compare-with-exec-update (`cmpx`) instructions choose the right encoding variant and preserve modifiers.
- Risks: `cmpx` spans multiple encoding families; wrong variant selection can still print plausibly but encode incorrectly.
- Study notes: Good file for seeing when source syntax defaults to `e32` vs forces `e64`.
