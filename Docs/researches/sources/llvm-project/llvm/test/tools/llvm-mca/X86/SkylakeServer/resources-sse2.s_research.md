# Research: sources/llvm-project/llvm/test/tools/llvm-mca/X86/SkylakeServer/resources-sse2.s

Source group: `group-007153-b6be957b35f4`
Grouped report: `Docs/researches/groups/group-007153-b6be957b35f4_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/SkylakeServer/resources-sse2.s`
- Purpose: extensive SSE2 regression suite covering FP double-precision ops, integer SIMD, conversions, fences, cache flush, non-temporal stores, and MMX/XMM transfer instructions.
- Important symbols/config: includes special stateful ops (`clflush`, `lfence`, `mfence`, `maskmovdqu`), many scalar/vector convert families, and a large set of packed integer ops with immediate/register/memory shift variants.
- Dependencies/integration: this is one of the main “coverage wall” files for the SKX X86 scheduler model; it depends on correct mnemonic canonicalization, legacy/SSE2 coexistence, and precise port accounting.
- Risks/study notes: because it is so broad, it is best read in clusters: FP arithmetic, conversions, moves, packed integer ALU, and fences/cache ops. `sqrt*`/`div*` and fence/cache instructions are the highest-sensitivity checks.
