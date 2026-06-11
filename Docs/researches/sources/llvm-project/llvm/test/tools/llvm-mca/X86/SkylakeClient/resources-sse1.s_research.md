# Research: sources/llvm-project/llvm/test/tools/llvm-mca/X86/SkylakeClient/resources-sse1.s

Source group: `group-007145-8547c50f7438`
Grouped report: `Docs/researches/groups/group-007145-8547c50f7438_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/SkylakeClient/resources-sse1.s`
Broad SSE1/MMX-era Skylake coverage spanning arithmetic, comparisons, scalar/vector conversions, divides/sqrts/reciprocal approximations, MXCSR loads/stores, moves, prefetches, fences, and assorted MMX helper ops. Important symbols are the mixed-domain instructions (`cvtpi2ps`, `cvtps2pi`, `maskmovq`, `ldmxcsr`, `stmxcsr`, `sfence`) and the checked distinction between fast logical/move ops, moderately expensive converts, and very expensive divider-backed ops (`div*`, `sqrt*`) that consume `SKLFPDivider`. Integration role is foundational: it validates legacy SIMD scheduling, MXCSR side-effect classification, and memory/register decomposition across a heterogeneous set of instructions. Risk/study note: because it mixes SSE, MMX, fences, and prefetch hints, failures can be noisy; use it as a map of instruction-class behavior rather than a single coherent execution theme.
