# Research: sources/llvm-project/llvm/test/MC/AMDGPU/gfx1251_asm_vop1_dpp16.s

Source group: `group-006812-248ee5c7562e`
Grouped report: `Docs/researches/groups/group-006812-248ee5c7562e_research.md`

## `sources/llvm-project/llvm/test/MC/AMDGPU/gfx1251_asm_vop1_dpp16.s`
- Purpose: positive encoding test for `gfx1251` support of DP-ALU VOP1 DPP16/row-share forms, with negative confirmation that `gfx1250` still rejects them.
- Important symbols/configuration: `llvm-mc -mcpu=gfx1251 -show-encoding` plus `not llvm-mc -mcpu=gfx1250`; checks cover `_dpp` spellings produced from base mnemonics when `row_share`/`row_mask`/`bank_mask` operands are present.
- Coverage focus: `v_mov_b64` and several FP64/int conversion VOP1 ops with `row_share`, `row_mask`, `bank_mask`, optional `fi`, and `bound_ctrl`; successful output rewrites mnemonics to `*_dpp`.
- Dependencies/integration role: validates a target-specific feature transition between `gfx1250` and `gfx1251`, including both parsing acceptance and exact encoding bytes.
- Risks: encoding checks are strict, and the test also assumes pretty-printer normalization of omitted defaults, for example printing default masks even when only `row_share` was written.
- Study notes: this file is useful for seeing which DP-ALU VOP1 operations gained DPP row-share support on `gfx1251` and how the assembler canonicalizes the printed form.
