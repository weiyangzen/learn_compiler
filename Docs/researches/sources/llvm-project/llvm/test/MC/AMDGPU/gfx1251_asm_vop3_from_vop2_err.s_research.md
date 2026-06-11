# Research: sources/llvm-project/llvm/test/MC/AMDGPU/gfx1251_asm_vop3_from_vop2_err.s

Source group: `group-006813-6a24d0982314`
Grouped report: `Docs/researches/groups/group-006813-6a24d0982314_research.md`

## `sources/llvm-project/llvm/test/MC/AMDGPU/gfx1251_asm_vop3_from_vop2_err.s`
- Purpose: negative coverage for VOP2-derived explicit `_e64_dpp` forms.
- Important symbols/config: rejects `dpp8`, rejects `quad_perm` with the DP-ALU row-share-only message, and rejects unsupported explicit variants like `v_fmaak_f{16,32}_e64_dpp` and `v_fmamk_f{16,32}_e64_dpp`.
- Dependencies/integration: exercises error-routing for explicit VOP3 spellings, which can differ from non-`_e64_dpp` aliases.
- Risks: explicit-spelling tests may duplicate behavior from sibling files, but they are valuable because parser dispatch can differ by mnemonic family.
- Study notes: confirms that explicit `_e64_dpp` support is curated per opcode, not automatically inherited by all VOP2 instructions.
