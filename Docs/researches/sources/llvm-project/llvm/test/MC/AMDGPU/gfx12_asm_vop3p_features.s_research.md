# Research: sources/llvm-project/llvm/test/MC/AMDGPU/gfx12_asm_vop3p_features.s

Source group: `group-006844-b43dfc6fb12c`
Grouped report: `Docs/researches/groups/group-006844-b43dfc6fb12c_research.md`

## `sources/llvm-project/llvm/test/MC/AMDGPU/gfx12_asm_vop3p_features.s`
- Purpose: feature-focused positive test for individual VOP3P modifier bits and their canonical printing, rather than opcode breadth.
- Important configuration: one `gfx1200` run; checks default-elision behavior as well as explicit nondefault printing.
- Important symbols/patterns: `op_sel` / `op_sel_hi` normalization for `v_pk_add_u16`; src2-specific selector behavior on `v_pk_fma_f16`; `neg_lo` / `neg_hi`; selected dot-product examples showing accepted negation/immediate forms; plain `v_dot2_*` tests confirm where negation is legal.
- Dependencies: canonical printer logic as much as encoder logic, since many cases verify that default feature settings disappear from the printed mnemonic.
- Integration role: targeted regression suite for feature-bit semantics and pretty-print canonicalization across packed ops.
- Risks: because it relies on printer normalization, backend formatting changes can fail tests without changing binary encodings. It also samples only a few opcodes per feature.
- Study notes: this file is the quickest way to learn defaults: many explicit `op_sel:[0,0]` / `op_sel_hi:[1,1]` forms collapse to the bare mnemonic, while nondefault high-half selections remain printed.
