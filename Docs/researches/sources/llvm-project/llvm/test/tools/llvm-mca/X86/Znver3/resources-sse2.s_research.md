# Research: sources/llvm-project/llvm/test/tools/llvm-mca/X86/Znver3/resources-sse2.s

Source group: `group-007168-a3d950ab70ed`
Grouped report: `Docs/researches/groups/group-007168-a3d950ab70ed_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/Znver3/resources-sse2.s`
Purpose: very broad Znver3 coverage for SSE2 scalar/vector FP, integer SIMD, MMX/XMM bridge instructions, cache flush/fences, non-temporal stores, conversions, and packed arithmetic/permutes/shifts. Important study notes are that the file distinguishes many scheduler classes: zero-latency reg-reg moves (`movapd/movdqa/movdqu/movupd`), expensive divides/sqrts (`divpd/divsd`, `sqrtpd/sqrtsd`), side-effecting memory-order ops (`clflush`, `lfence`, `mfence`), and extensive FP-resource usage for XMM/MMX packed integer operations. Integration role is effectively a conformance grid for the Znver3 SSE2 scheduling model, catching regressions in operand folding, domain crossings, and resource attribution. Risks are sheer size and alias sensitivity; this is likely high-value but high-maintenance because one scheduler-table tweak can invalidate hundreds of check lines.
