# Research: sources/llvm-project/llvm/test/MC/X86/avx512vp2intersectvl-32-att.s

Source group: `group-006982-e1f71711d91e`
Grouped report: `Docs/researches/groups/group-006982-e1f71711d91e_research.md`

## `sources/llvm-project/llvm/test/MC/X86/avx512vp2intersectvl-32-att.s`
- Purpose: tests AVX-512VL VP2INTERSECT encodings in 32-bit AT&T syntax for XMM/YMM `d` and `q` element variants.
- Important configuration: `-triple i386-unknown-unknown`; includes scaled-index addressing, boundary displacements, and broadcast forms with width-specific factors.
- Dependencies/integration: exercises VL-only EVEX forms, 32-bit addressing, and mask destinations.
- Integration role: narrows VP2INTERSECT coverage to the VL subset, which has different width bits and compressed-disp behavior from ZMM forms.
- Risks/study notes: note how displacement limits differ between XMM and YMM cases, indicating width-scaled addressing expectations.
