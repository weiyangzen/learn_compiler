# Research: sources/llvm-project/llvm/test/MC/AMDGPU/gfx1250_asm_vop1.s

Source group: `group-006806-ed2951a839a0`
Grouped report: `Docs/researches/groups/group-006806-ed2951a839a0_research.md`

## `sources/llvm-project/llvm/test/MC/AMDGPU/gfx1250_asm_vop1.s`
Purpose: main positive VOP1 coverage for gfx1250 with `+real-true16`, including round-trip assembly/disassembly. Important configuration is explicit lane syntax like `v5.l`, `v5.h`, `v1.l`, `v1.h`, plus `GFX1250-ASM` vs `GFX1250-DIS` checks that expose disassembler canonicalization such as `lit64(...)`. Dependencies are both assembler and disassembler, `%extract-encodings`, and the same new gfx1250 VOP1 opcode family as the fake16 variant. Integration role: protects true16 lane parsing, printing, and encoding bit selection for low/high halves. Study note: the TODO on `v_mov_b64` shows an intentional known limitation around 32-bit vs `lit64` literal printing.
