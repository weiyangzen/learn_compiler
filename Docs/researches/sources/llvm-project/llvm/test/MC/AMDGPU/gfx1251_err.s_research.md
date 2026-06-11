# Research: sources/llvm-project/llvm/test/MC/AMDGPU/gfx1251_err.s

Source group: `group-006813-6a24d0982314`
Grouped report: `Docs/researches/groups/group-006813-6a24d0982314_research.md`

## `sources/llvm-project/llvm/test/MC/AMDGPU/gfx1251_err.s`
- Purpose: minimal regression test for a top-level `gfx1251` diagnostic.
- Important symbols/config: single invalid `v_mov_b64 ... quad_perm:[1,1,1,1]`; checks the DP-ALU-specific diagnostic and caret placement.
- Dependencies/integration: very small sentinel for global assembler behavior outside the more specialized file groups.
- Risks: redundant with larger error suites, but useful as a direct smoke test if broader files are split or refactored.
- Study notes: reinforces the architectural rule visible across the `gfx1251` DPP tests: DP ALU DPP supports `row_share`, not `quad_perm`.
