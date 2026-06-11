# Research: sources/llvm-project/llvm/test/MC/X86/SSE-32.s

Source group: `group-006956-cb265b4619dc`
Grouped report: `Docs/researches/groups/group-006956-cb265b4619dc_research.md`

## `sources/llvm-project/llvm/test/MC/X86/SSE-32.s`
- Purpose: broad 32-bit SSE/SSE1 encoding regression covering arithmetic, comparisons, moves, conversions, MMX-SSE crossover ops, and fences.
- Important coverage: packed/scalar variants (`addps`/`addss`, etc.), immediate-bearing ops (`cmpeq*`, `shufps`), MMX interop (`cvtpi2ps`, `cvtps2pi`, `pinsrw`, `pextrw`, `pmovmskb`), and many memory addressing modes including absolute disp32.
- Integration role and study notes: this acts as a dense opcode matrix for legacy SSE encodings and operand-order conventions. Because it is huge and repetitive, it is best used as a reference for representative forms rather than trying to memorize every case.
