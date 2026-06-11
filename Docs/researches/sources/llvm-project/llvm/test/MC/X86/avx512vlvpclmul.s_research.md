# Research: sources/llvm-project/llvm/test/MC/X86/avx512vlvpclmul.s

Source group: `group-006982-e1f71711d91e`
Grouped report: `Docs/researches/groups/group-006982-e1f71711d91e_research.md`

## `sources/llvm-project/llvm/test/MC/X86/avx512vlvpclmul.s`
- Purpose: tests AVX-512VL `vpclmulqdq` encodings with immediate operand in XMM and YMM forms.
- Important configuration: `-triple x86_64-unknown-unknown`; covers `$1`, register forms, and memory forms with varied displacements.
- Dependencies/integration: touches EVEX encoding for carry-less multiply and immediate-byte placement.
- Integration role: catches regressions where VL `vpclmulqdq` might be encoded as legacy/VEX CLMUL or with wrong EVEX width bits.
- Risks/study notes: narrower than most neighboring files: no masks, broadcasts, or alternate immediates, so failures here likely point to opcode/immediate/addressing issues.
