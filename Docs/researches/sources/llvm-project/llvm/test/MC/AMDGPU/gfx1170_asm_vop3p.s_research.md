# Research: sources/llvm-project/llvm/test/MC/AMDGPU/gfx1170_asm_vop3p.s

Source group: `group-006763-4f43ea746067`
Grouped report: `Docs/researches/groups/group-006763-4f43ea746067_research.md`

## `sources/llvm-project/llvm/test/MC/AMDGPU/gfx1170_asm_vop3p.s`
Purpose: positive coverage for GFX1170 VOP3P instructions and dot-product instructions, with round-trip disassembly checks.

Important symbols/configuration: covers `v_pk_{min,max,minium,maximum}_f16`-style packed ops and `v_dot4_f32_{fp8,bf8}_{bf8,fp8}` families. Important modifiers are `op_sel`, `op_sel_hi`, `neg_lo`, `neg_hi`, and `clamp`. Source operand classes include VGPR, SGPR, special regs, inline literals, and full literals.

Dependencies/integration: stresses VOP3P-specific operand packing and canonical printer behavior distinct from plain VOP3. Dot4 instructions are especially important because they use different modifier legality than packed min/max.

Risks/study notes: packed ops accept a broad modifier space, but dot4 ops accept only a restricted subset; that distinction is enforced in the error files. This file is the positive baseline for those rules.
