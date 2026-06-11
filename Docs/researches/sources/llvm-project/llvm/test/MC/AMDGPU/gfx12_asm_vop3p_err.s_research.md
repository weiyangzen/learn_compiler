# Research: sources/llvm-project/llvm/test/MC/AMDGPU/gfx12_asm_vop3p_err.s

Source group: `group-006844-b43dfc6fb12c`
Grouped report: `Docs/researches/groups/group-006844-b43dfc6fb12c_research.md`

## `sources/llvm-project/llvm/test/MC/AMDGPU/gfx12_asm_vop3p_err.s`
- Purpose: broad negative test suite for illegal VOP3P modifier combinations, especially on packed dot-product instructions.
- Important configuration: `not llvm-mc` on `gfx1200`, with many expected error sites.
- Important symbols/patterns: disallowed `clamp`, invalid `neg_lo`/`neg_hi` patterns, forbidden `op_sel`/`op_sel_hi` on 4-bit and 8-bit packed dot opcodes, and exhaustive invalid selector combinations for `v_dot4_*` and `v_dot8_*` integer/unsigned forms.
- Dependencies: semantic validation rules in the assembler for per-opcode feature availability.
- Integration role: acts as the guardrail counterpart to the giant positive VOP3P corpus, documenting which modifier fields are opcode-specific rather than universally legal.
- Risks: very verbose and repetitive, which makes maintenance noisier; however, that repetition is the point because it nails down the exact accepted modifier lattice.
- Study notes: this is the clearest source for the rule that packed 4-/8-bit dot instructions do not participate in the normal VOP3P `op_sel` family and have tightly constrained negation bits.
