# Research: sources/llvm-project/llvm/test/MC/AMDGPU/gfx1251_asm_vop3_from_vop1_err.s

Source group: `group-006813-6a24d0982314`
Grouped report: `Docs/researches/groups/group-006813-6a24d0982314_research.md`

## `sources/llvm-project/llvm/test/MC/AMDGPU/gfx1251_asm_vop3_from_vop1_err.s`
- Purpose: negative counterpart for VOP1-derived `e64_dpp` instructions.
- Important symbols/config: rejects `dpp8:[...]`, rejects `quad_perm:[...]` with the DP-ALU-specific message, and rejects unsupported `_e64_dpp` spellings like `v_rcp_f64_e64_dpp`, `v_rsq_f64_e64_dpp`, `v_sqrt_f64_e64_dpp`.
- Dependencies/integration: verifies separation between parser-accepted DPP syntax and per-instruction feature enablement.
- Risks: multiple failure modes are mixed in one file; if instruction support broadens later, expected diagnostics may need reclassification rather than simple deletion.
- Study notes: clarifies two layers of validation: modifier legality (`row_share` only) and instruction availability (`e64_dpp variant ... not supported`).
