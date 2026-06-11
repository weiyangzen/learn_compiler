# Research: sources/llvm-project/llvm/test/MC/X86/avx512vp2intersectvl-64-intel.s

Source group: `group-006982-e1f71711d91e`
Grouped report: `Docs/researches/groups/group-006982-e1f71711d91e_research.md`

## `sources/llvm-project/llvm/test/MC/X86/avx512vp2intersectvl-64-intel.s`
- Purpose: Intel-syntax version of the 64-bit AVX-512VL VP2INTERSECT tests.
- Important configuration: typed Intel memory operands with RIP-relative broadcast scalars, plus high vector registers and high index/base registers.
- Dependencies/integration: Intel parser, memory operand classification, EVEX VL encoding.
- Integration role: keeps Intel syntax aligned with AT&T coverage for tricky VL+broadcast+RIP-relative combinations.
- Risks/study notes: this is a good parser study file because it shows the exact Intel spellings LLVM expects for scalar broadcasts in VL forms.
