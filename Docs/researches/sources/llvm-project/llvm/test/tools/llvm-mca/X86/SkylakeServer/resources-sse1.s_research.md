# Research: sources/llvm-project/llvm/test/tools/llvm-mca/X86/SkylakeServer/resources-sse1.s

Source group: `group-007153-b6be957b35f4`
Grouped report: `Docs/researches/groups/group-007153-b6be957b35f4_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/SkylakeServer/resources-sse1.s`
- Purpose: broad SSE1 coverage including scalar/vector FP arithmetic, conversions, comparisons, cache-control/state ops, non-temporal stores, MMX/SSE crossover, and prefetch hints.
- Important symbols/config: notable outliers are `div*`/`sqrt*` on the FP divider, `ldmxcsr`/`stmxcsr`/`sfence`/`maskmovq` as side-effecting or memory-order instructions, and many move variants with distinct load/store behavior.
- Dependencies/integration: exercises SSE1 opcode decoding, MMX interop, prefetch and fence metadata, and the SKX FP/resource model. The `CHECK` tables also show which ops are pure ALU, load-folded, or store-bound.
- Risks/study notes: this file mixes several subsystems, so failures may come from arithmetic scheduling, memory-op metadata, or legacy MMX bridges. Divide/sqrt and control-state instructions are the most informative spots.
