# Research: sources/llvm-project/llvm/test/MC/X86/avx512vp2intersect-64-att.s

Source group: `group-006982-e1f71711d91e`
Grouped report: `Docs/researches/groups/group-006982-e1f71711d91e_research.md`

## `sources/llvm-project/llvm/test/MC/X86/avx512vp2intersect-64-att.s`
- Purpose: 64-bit AT&T syntax coverage for `vp2intersectd`/`vp2intersectq`.
- Important configuration: `-triple x86_64`; uses `%rdi/%rsi`, high vector registers like `%zmm9`, and broadcast forms from memory.
- Dependencies/integration: tests 64-bit addressing and EVEX register extension in the VP2INTERSECT encoder.
- Integration role: complements the 32-bit file by checking the same instruction family under 64-bit addressing and register naming.
- Risks/study notes: the move from `%zmm4` to `%zmm9`/`%ymm9`/`%xmm9` is useful for verifying high-register encoding paths, not just syntax translation.
