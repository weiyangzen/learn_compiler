# Research: sources/llvm-project/llvm/test/MC/X86/avx512vp2intersect-32-att.s

Source group: `group-006982-e1f71711d91e`
Grouped report: `Docs/researches/groups/group-006982-e1f71711d91e_research.md`

## `sources/llvm-project/llvm/test/MC/X86/avx512vp2intersect-32-att.s`
- Purpose: validates 32-bit-target AT&T syntax encodings for `vp2intersectd`/`vp2intersectq` across XMM/YMM/ZMM.
- Important configuration: `-triple i386 -show-encoding`; includes broadcast memory forms like `{1to8}`, `{1to4}`, `{1to2}` and varying destination mask registers such as `%k0` and `%k6`.
- Dependencies/integration: exercises 32-bit addressing, EVEX mask-destination syntax, element-size-dependent broadcast factors, and MC parsing for VP2INTERSECT.
- Integration role: regression coverage for the unusual VP2INTERSECT operand model where the destination is a mask register rather than a vector register.
- Risks/study notes: repeated cases with different registers are important because VP2INTERSECT stresses EVEX register-extension fields plus broadcast interpretation.
