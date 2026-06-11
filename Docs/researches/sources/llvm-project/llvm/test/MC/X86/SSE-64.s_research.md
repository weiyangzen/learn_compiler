# Research: sources/llvm-project/llvm/test/MC/X86/SSE-64.s

Source group: `group-006956-cb265b4619dc`
Grouped report: `Docs/researches/groups/group-006956-cb265b4619dc_research.md`

## `sources/llvm-project/llvm/test/MC/X86/SSE-64.s`
- Purpose: x86-64 counterpart to the SSE encoding matrix, emphasizing 64-bit addressing and REX interactions.
- Important coverage: same major SSE families plus 64-bit scalar-int conversions (`cvtsi2ssq`, `cvtss2si`/`cvttss2si` into `%r13d`/`%r15`), extended GPR destinations for `movmskps`, `pextrw`, `pmovmskb`, and signed 8-bit displacement addressing.
- Integration role and study notes: this file is especially useful for studying how legacy SSE opcodes coexist with REX.W and extended registers. It complements, rather than replaces, the 32-bit file because some conversions and destination register behaviors are x86-64-specific.
