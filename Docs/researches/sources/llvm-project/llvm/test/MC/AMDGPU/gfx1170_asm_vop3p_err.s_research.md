# Research: sources/llvm-project/llvm/test/MC/AMDGPU/gfx1170_asm_vop3p_err.s

Source group: `group-006763-4f43ea746067`
Grouped report: `Docs/researches/groups/group-006763-4f43ea746067_research.md`

## `sources/llvm-project/llvm/test/MC/AMDGPU/gfx1170_asm_vop3p_err.s`
Purpose: negative tests for illegal non-DPP VOP3P dot4 modifiers.

Important symbols/configuration: rejects `clamp`, any `op_sel`/`op_sel_hi` on dot4 instructions, and invalid `neg_lo`/`neg_hi` patterns where earlier operand positions are negated. Valid forms in the positive file only allow the third source lane to be negated.

Dependencies/integration: tied to the parser’s instruction-specific modifier validation and diagnostic wording (`not a valid operand`, `invalid neg_lo operand`, `invalid neg_hi operand`).

Risks/study notes: this file documents a non-obvious contract: dot4 shares VOP3P encoding space but not the full packed-op modifier set.
