# Research: sources/llvm-project/llvm/test/MC/X86/avx512_bf16_vl-64-att.s

Source group: `group-006975-fd36f03c48ac`
Grouped report: `Docs/researches/groups/group-006975-fd36f03c48ac_research.md`

## `sources/llvm-project/llvm/test/MC/X86/avx512_bf16_vl-64-att.s`
- Purpose: 64-bit AT&T syntax tests for BF16 VL instructions.
- Key coverage: `xmm` and `ymm` forms of `vcvtne2ps2bf16`, `vcvtneps2bf16`, and `vdpbf16ps`, including masking, zeroing, and broadcasts.
- Important configuration: `x86_64` triple; uses high registers and 64-bit addressing to exercise EVEX extension bits with VL encodings.
- Notable cases: `vcvtneps2bf16x`/`y` printer aliases for memory-source width distinctions.
- Integration role: combines VL semantics with 64-bit register/address expansion, which is a common source of encoding mistakes.
- Risks/study notes: boundary displacements and high-register usage make this a better EVEX study reference than the 32-bit VL file.
