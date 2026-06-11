# Research: sources/llvm-project/llvm/test/MC/X86/avx512vl_vaes-att.s

Source group: `group-006982-e1f71711d91e`
Grouped report: `Docs/researches/groups/group-006982-e1f71711d91e_research.md`

## `sources/llvm-project/llvm/test/MC/X86/avx512vl_vaes-att.s`
- Purpose: verifies EVEX encodings for AVX-512VL VAES ops in AT&T syntax: `vaesenc`, `vaesenclast`, `vaesdec`, `vaesdeclast`.
- Important configuration: `-triple x86_64-unknown-unknown`; covers XMM/YMM register and memory forms, including extreme positive/negative displacements and high-numbered vector registers like `%xmm21`.
- Dependencies/integration: exercises X86 MC instruction matching and EVEX encoding for VAES VL forms.
- Integration role: ensures the AVX-512VL AES forms do not regress from older VEX VAES encodings and that register-extension bits are emitted correctly.
- Risks/study notes: there are no mask/broadcast/zeroing cases here, so the test scope is narrower than the GFNI/VNNI files; it is mainly about opcode map and addressing.
