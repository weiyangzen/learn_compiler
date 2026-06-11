# Research: sources/llvm-project/llvm/test/MC/AMDGPU/gfx1250_asm_vop2.s

Source group: `group-006806-ed2951a839a0`
Grouped report: `Docs/researches/groups/group-006806-ed2951a839a0_research.md`

## `sources/llvm-project/llvm/test/MC/AMDGPU/gfx1250_asm_vop2.s`
Purpose: broad positive coverage for new gfx1250 VOP2-class instructions, especially `v_fmac_f64`, 64-bit integer ALU ops `v_add_nc_u64`/`v_sub_nc_u64`/`v_mul_u64`, and mixed-literal fused ops `v_fmamk_f64`/`v_fmaak_f64`. Important symbols/configuration include e32 vs e64 forms, special registers (`vcc`, `exec`, `src_scc`), inline constants, `lit64(...)`, clamp and mul/div modifiers on allowed forms, and dual asm/disasm expectations. Dependencies are gfx1250 subtarget support, `%extract-encodings`, and gfx1200 negative gating in the same file. Integration role: this is the main executable spec for newly added 64-bit arithmetic and literal-handling rules. Risks/study notes: literal canonicalization is subtle here, especially where assembler accepts compact numeric spellings but disassembler prefers `lit64(...)`; the file also documents where an operand mix forces e64.
