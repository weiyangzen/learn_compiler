# Research: sources/llvm-project/llvm/test/MC/X86/avx512vp2intersect-64-intel.s

Source group: `group-006982-e1f71711d91e`
Grouped report: `Docs/researches/groups/group-006982-e1f71711d91e_research.md`

## `sources/llvm-project/llvm/test/MC/X86/avx512vp2intersect-64-intel.s`
- Purpose: Intel-syntax version of the 64-bit VP2INTERSECT tests.
- Important configuration: `-x86-asm-syntax=intel -output-asm-variant=1`; checks typed memory operands and Intel ordering with mask destination first.
- Dependencies/integration: Intel parser plus EVEX encoding backend for 64-bit target mode.
- Integration role: protects the Intel frontend for a relatively uncommon AVX-512 instruction family with broadcasted scalar memory operands.
- Risks/study notes: because the underlying encodings mirror the AT&T file, this is primarily a parser/pretty-printer regression suite.
