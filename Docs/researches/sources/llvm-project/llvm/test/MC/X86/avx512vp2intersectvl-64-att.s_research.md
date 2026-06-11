# Research: sources/llvm-project/llvm/test/MC/X86/avx512vp2intersectvl-64-att.s

Source group: `group-006982-e1f71711d91e`
Grouped report: `Docs/researches/groups/group-006982-e1f71711d91e_research.md`

## `sources/llvm-project/llvm/test/MC/X86/avx512vp2intersectvl-64-att.s`
- Purpose: 64-bit AT&T syntax coverage for AVX-512VL VP2INTERSECT `d`/`q` forms.
- Important configuration: `-triple x86_64-unknown-unknown`; covers `%xmm23/%ymm23` with `%xmm24/%ymm24`, RIP-relative broadcast memory, and high GPR/index register combinations.
- Dependencies/integration: depends on 64-bit address encoding, RIP-relative memory parsing, EVEX VL width handling, and mask-register destination encoding.
- Integration role: stresses the encoder with high-numbered registers and 64-bit-only addressing modes absent from the 32-bit variant.
- Risks/study notes: RIP-relative broadcast cases are a likely regression point because they combine EVEX broadcast with special addressing encoding.
