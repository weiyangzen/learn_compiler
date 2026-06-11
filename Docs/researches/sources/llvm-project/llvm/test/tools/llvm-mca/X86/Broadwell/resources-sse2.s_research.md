# Research: sources/llvm-project/llvm/test/tools/llvm-mca/X86/Broadwell/resources-sse2.s

Source group: `group-007097-cc3f3e5040d7`
Grouped report: `Docs/researches/groups/group-007097-cc3f3e5040d7_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/Broadwell/resources-sse2.s`
- Purpose: very large SSE2 coverage set including FP double-precision ops, integer SIMD, conversions, loads/stores, non-temporal stores, fences, cache flush, and MMX/XMM transfer instructions.
- Important symbols/configuration: exercises many categories: `divpd/divsd` and `sqrtpd/sqrtsd` hit `BWFPDivider`; `clflush`, `lfence`, `mfence`, and `maskmovdqu` are side-effecting; packed integer shifts have separate immediate/register/memory forms with distinct uOp counts.
- Dependencies/integration: central regression file for Broadwell SSE2 scheduling/resource tables and syntax normalization across XMM/MMX/memory variants.
- Risks: breadth makes it sensitive to almost any SSE2 backend adjustment; several instructions also check conservative memory/side-effect flags, not just timing.
- Study notes: this is the best single file here for studying how Broadwell differentiates arithmetic, shuffle, conversion, cache-control, and non-temporal store behavior within one ISA extension.
