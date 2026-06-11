# Research: sources/llvm-project/llvm/test/MC/X86/avx512vpclmul.s

Source group: `group-006982-e1f71711d91e`
Grouped report: `Docs/researches/groups/group-006982-e1f71711d91e_research.md`

## `sources/llvm-project/llvm/test/MC/X86/avx512vpclmul.s`
- Purpose: full-width AVX-512 `vpclmulqdq` encoding checks for ZMM in AT&T syntax.
- Important configuration: `-triple x86_64-unknown-unknown`; tests `$1` immediate, register form, and representative memory forms with wide displacements.
- Dependencies/integration: EVEX carry-less multiply encoding, immediate-byte placement, and ZMM-width address scaling.
- Integration role: complements the VL file so both AVX-512 width families are covered.
- Risks/study notes: coverage is intentionally minimal but sufficient to catch opcode-map or width-bit regressions.
