# Research: sources/llvm-project/llvm/test/MC/X86/SHA-64.s

Source group: `group-006956-cb265b4619dc`
Grouped report: `Docs/researches/groups/group-006956-cb265b4619dc_research.md`

## `sources/llvm-project/llvm/test/MC/X86/SHA-64.s`
- Purpose: x86-64 version of the SHA extension encoding tests.
- Important coverage: same SHA instruction families as 32-bit, but stresses REX prefix behavior via `%xmm15` versus `%xmm6`, plus 64-bit addressing forms with signed 8-bit displacements.
- Integration role and study notes: this file is valuable for seeing how extended XMM registers alter prefix bytes in legacy SSE-style opcode maps. It remains encoding-only; no round-trip or feature checks are present.
