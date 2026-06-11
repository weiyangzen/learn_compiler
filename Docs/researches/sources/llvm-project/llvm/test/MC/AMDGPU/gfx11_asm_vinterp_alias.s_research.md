# Research: sources/llvm-project/llvm/test/MC/AMDGPU/gfx11_asm_vinterp_alias.s

Source group: `group-006770-20b9f68b9b0e`
Grouped report: `Docs/researches/groups/group-006770-20b9f68b9b0e_research.md`

## `sources/llvm-project/llvm/test/MC/AMDGPU/gfx11_asm_vinterp_alias.s`
- Purpose: alias/canonicalization test for a single VINTERP mnemonic.
- Important symbol: `v_interp_p2_new_f32` must print back as canonical `v_interp_p2_f32 ... wait_exp:0`.
- Dependencies/integration: guards mnemonic alias tables and the asm printer’s choice of canonical spellings.
- Risks/study notes: tiny but important; alias regressions often show up in assembly round-tripping before encoding breaks.
