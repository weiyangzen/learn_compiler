# Research: sources/llvm-project/llvm/test/MC/AMDGPU/gfx11_asm_vop2_fake16_err.s

Source group: `group-006775-69f70d96afa7`
Grouped report: `Docs/researches/groups/group-006775-69f70d96afa7_research.md`

## `sources/llvm-project/llvm/test/MC/AMDGPU/gfx11_asm_vop2_fake16_err.s`
Purpose: broad negative matrix for fake16 mode, proving unsupported operand combinations, unsupported mnemonics, and unsupported DPP variants are rejected on `gfx1100`.
Important configuration: `gfx1100`, `-real-true16`, null output; assertions use a single `GFX11` error prefix.
Important symbols/patterns: rejects fake16 VOP2/DPP forms that use disallowed `v255` placements, rejects unsupported instructions like `v_max_num_f16` and `v_min_num_f16` on this GPU, and rejects packed instruction DPP usage such as `v_pk_fmac_f16_dpp`.
Dependencies: depends on assembler instruction tables, operand validators, GPU feature gating, and exact error text distinguishing “operands are not valid,” “instruction not supported,” and “dpp variant ... is not supported.”
Integration role: this is the defensive counterpart to the positive fake16 DPP tests, documenting boundaries of what fake16 syntax may not encode on `gfx1100`.
Risks/study notes: because many failures share the same top-level message, this file is best read as a capability boundary map; the clearest semantic nuggets are that some f16 ops require promotion or a different mode, and some mnemonics exist only on later GPUs or without DPP forms.
