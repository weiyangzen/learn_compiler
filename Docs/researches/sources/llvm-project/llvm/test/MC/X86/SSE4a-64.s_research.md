# Research: sources/llvm-project/llvm/test/MC/X86/SSE4a-64.s

Source group: `group-006958-e8662e596ce5`
Grouped report: `Docs/researches/groups/group-006958-e8662e596ce5_research.md`

## `sources/llvm-project/llvm/test/MC/X86/SSE4a-64.s`
- Purpose: 64-bit SSE4a encoding test.
- Important coverage: same SSE4a instructions as the 32-bit file, but with extended XMM registers (`%xmm8`, `%xmm14`) and 64-bit addressing forms.
- Configuration/details: validates REX prefixes on XMM register operands and absolute disp32 memory forms for `movntsd`/`movntss`.
- Dependencies: uses the X86-64 MC encoder’s handling of high XMM registers and AMD SSE4a instruction selection.
- Integration role: verifies that AMD-only encodings remain correct when combined with 64-bit register extension rules.
- Risks/study notes: coverage is intentionally small; duplicated `movntss %xmm14, 485498096` lines suggest the test favors redundancy over breadth.
