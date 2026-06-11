# Research: sources/llvm-project/llvm/test/MC/AMDGPU/gfx13_asm_vop3p_features.s

Source group: `group-006872-336de4ab2a5d`
Grouped report: `Docs/researches/groups/group-006872-336de4ab2a5d_research.md`

## `sources/llvm-project/llvm/test/MC/AMDGPU/gfx13_asm_vop3p_features.s`
- Purpose: targeted feature test for VOP3P modifier semantics on GFX13, especially defaults versus explicit non-default encodings.
- Important configuration: same `llvm-mc` + `FileCheck` + round-trip setup, but the content is organized by feature rather than by opcode family.
- Important symbols: `v_pk_add_u16` is used to probe `op_sel` and `op_sel_hi`; `v_pk_fma_f16` probes `src2` selector bits plus `neg_lo` / `neg_hi`; DOT instructions (`v_dot4_*`, `v_dot8_*`) probe `neg_lo` handling and immediate printing.
- Key behavior under test: explicit default modifiers should disappear in canonical disassembly, while non-default encodings must print. Examples include `op_sel:[0,0]` and `op_sel_hi:[1,1]` collapsing away for `v_pk_add_u16`, versus `op_sel_hi:[0,0]` remaining visible.
- Dependencies: AMDGPU printer/parser default-value logic in addition to raw opcode encoding.
- Integration role: this file complements the larger opcode matrix by pinning down feature-bit semantics that are easy to regress when changing operand definitions or printer rules.
- Risks: compact but subtle; failures here often indicate canonicalization drift rather than outright encoding breakage. The DOT cases also show slightly non-obvious normalization, such as partial `neg_lo` arrays printing in expanded form.
- Study notes: this is the best file for learning the default-state model of VOP3P modifiers. It shows which selector/negation combinations are semantically default, which ones are explicitly encoded, and how the disassembler chooses whether to print them.
