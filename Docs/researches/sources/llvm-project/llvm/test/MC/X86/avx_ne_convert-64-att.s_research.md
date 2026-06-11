# Research: sources/llvm-project/llvm/test/MC/X86/avx_ne_convert-64-att.s

Source group: `group-006982-e1f71711d91e`
Grouped report: `Docs/researches/groups/group-006982-e1f71711d91e_research.md`

## `sources/llvm-project/llvm/test/MC/X86/avx_ne_convert-64-att.s`
- Purpose: 64-bit AT&T syntax coverage for the same NE-convert/broadcast family as the 32-bit file.
- Important configuration: uses `%rip` memory, high base/index registers like `%r8`/`%r14`, and the same XMM/YMM split across `vbcstne*`, `vcvtnee*`, `vcvtneo*`, and `{vex} vcvtneps2bf16*`.
- Dependencies/integration: 64-bit address encoding, RIP-relative handling, and VEX conversion encoders.
- Integration role: complements the 32-bit file with 64-bit-only addressing paths and register-extension cases.
- Risks/study notes: `%rip` forms make this a good reference for how these instructions behave with position-independent addressing.
