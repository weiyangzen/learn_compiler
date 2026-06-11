# Research: sources/llvm-project/llvm/test/MC/X86/avx_clmul-att.s

Source group: `group-006982-e1f71711d91e`
Grouped report: `Docs/researches/groups/group-006982-e1f71711d91e_research.md`

## `sources/llvm-project/llvm/test/MC/X86/avx_clmul-att.s`
- Purpose: VEX-era CLMUL syntax coverage, including mnemonic aliases `vpclmulhqhqdq`, `vpclmulhqlqdq`, `vpclmullqhqdq`, `vpclmullqlqdq`, plus raw `vpclmulqdq`.
- Important configuration: `-triple x86_64-unknown-unknown`; verifies that aliases lower to `vpclmulqdq` with the correct immediate (`0x11`, `0x01`, `0x10`, `0x00`).
- Dependencies/integration: depends on mnemonic alias mapping in the assembler frontend and correct VEX encoding.
- Integration role: protects legacy AVX CLMUL user-facing spellings that are semantically just immediate presets.
- Risks/study notes: this file is more about parser alias handling than raw opcode generation.
