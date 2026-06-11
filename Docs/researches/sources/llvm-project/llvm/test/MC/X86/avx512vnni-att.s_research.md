# Research: sources/llvm-project/llvm/test/MC/X86/avx512vnni-att.s

Source group: `group-006982-e1f71711d91e`
Grouped report: `Docs/researches/groups/group-006982-e1f71711d91e_research.md`

## `sources/llvm-project/llvm/test/MC/X86/avx512vnni-att.s`
- Purpose: ZMM-width companion to the VL VNNI tests, validating full AVX-512 VNNI encodings in AT&T syntax.
- Important configuration: `-triple x86_64-unknown-unknown`; covers ZMM register/memory forms, high registers, `k2` masking, and large displacement values.
- Dependencies/integration: uses EVEX ZMM encoding paths, mask register encoding, and zmm-sized compressed displacement rules.
- Integration role: ensures full-width VNNI support is stable independently of the VL subset.
- Risks/study notes: compare this with the VL file to study how EVEX P2 bits change between YMM/XMM and ZMM encodings; semantics are not checked, only emitted bytes.
