# Research: sources/llvm-project/llvm/test/MC/AMDGPU/mimg-err.s

Source group: `group-006898-72837bbb2f27`
Grouped report: `Docs/researches/groups/group-006898-72837bbb2f27_research.md`

## `sources/llvm-project/llvm/test/MC/AMDGPU/mimg-err.s`
- Purpose: negative validation for MIMG operand rules across several GPU families, especially data-size vs `dmask`/`tfe`/`d16` consistency and gather/atomic `dmask` legality.
- Important configuration: same source is assembled against `tahiti`, `fiji`, `gfx900`, and `gfx90a`, with different expected diagnostics per target prefix.
- Important symbols/cases: invalid atomic `dmask`, mismatched destination tuple widths, `tfe` interactions, `image_gather4_cl` requiring exactly one `dmask` bit, and the different gfx90a wording (`invalid operand for instruction`) vs older GPUs’ richer size/dmask messages.
- Dependencies/integration: depends on target-specific operand validation logic in the AMDGPU assembler, not just mnemonic support.
- Risks/study notes: this file shows that diagnostics are intentionally target-dependent. It is useful when changing validator ordering, because gfx90a often fails earlier with generic operand errors while older targets reach specialized size checks.
