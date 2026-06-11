# Research: sources/llvm-project/llvm/test/MC/AMDGPU/gfx1250_asm_vop3cx.s

Source group: `group-006810-19d6955307c4`
Grouped report: `Docs/researches/groups/group-006810-19d6955307c4_research.md`

## `sources/llvm-project/llvm/test/MC/AMDGPU/gfx1250_asm_vop3cx.s`
- Purpose: broad encoding test for `gfx1250` `v_cmpx_*_e64` VOP3C compare instructions across many type/condition variants and operand classes.
- Important configuration: single positive run, `llvm-mc -triple=amdgcn -mcpu=gfx1250 -show-encoding`, checked with `GFX1250`. No negative path here; focus is exhaustive encoding acceptance/canonical disassembly.
- Important symbols/features: massive operand matrix over compare families such as `class`, `eq`, `ge`, `gt`, `le`, `lg`, `lt`, `ne`, `neq`, `nge`, `ngt`, `nle`, `nlg`, `nlt`, `o`, `u` and over element types `f16/f32/f64`, `i16/i32/i64`, `u16/u32/u64`. It explicitly exercises many operand classes: vector regs, scalar regs, register pairs, `vcc`, `exec`, `ttmp`, `m0`, `null`, inline literals (`-1`, `0.5`), 16-bit/32-bit literals, and source modifiers `-`, `| |`, `clamp`.
- Dependencies/integration role: this is high-value MC coverage for operand encoding rules, literal handling, register-class legality, source modifier bits, and canonical printing of special registers/pairs. It is effectively a reference matrix for VOP3C compare operand encoding on `gfx1250`.
- Risks: because the file is extremely repetitive, omissions are hard to spot manually and failures can be noisy. It verifies assembler/disassembler text and bytes, but not actual compare semantics or EXEC/VCC side effects.
- Study notes: treat it as an operand-encoding catalog. The most useful patterns are how special registers map into encoding fields, when extra literal dwords are appended, and how source modifiers alter the second encoding byte without changing mnemonic family.
