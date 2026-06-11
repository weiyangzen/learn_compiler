# Research: sources/llvm-project/llvm/test/MC/X86/avx512gfni-att.s

Source group: `group-006980-f5007c6d9c99`
Grouped report: `Docs/researches/groups/group-006980-f5007c6d9c99_research.md`

## `sources/llvm-project/llvm/test/MC/X86/avx512gfni-att.s`
This file tests AT&T-syntax encoding of AVX512 GFNI instructions with `llvm-mc --show-encoding`, covering `vgf2p8affineinvqb`, `vgf2p8affineqb`, and `vgf2p8mulb`. Important configuration points are EVEX masked forms (`{%k2}`), immediate operands (`$7`) for affine variants, plain memory operands, broadcast memory forms `(%rcx){1to8}`, and a range of boundary displacements including large positive and negative indexed addresses. Its integration role is to pin the assembler’s AT&T operand ordering and EVEX encoding choices for GFNI, including broadcast handling and the opcode distinction between affine, affine-inverse, and multiply forms. Risks: scope is limited to ZMM-width AT&T syntax and encoding emission; it does not check Intel syntax parity or semantic correctness. Study note: this is a compact reference for GFNI tuple/broadcast behavior and for how LLVM represents boundary displacements in checked assembly output.
