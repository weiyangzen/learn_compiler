# Research: sources/llvm-project/llvm/test/tools/llvm-mca/X86/Znver1/resources-sse2.s

Source group: `group-007157-8bc8030e91c7`
Grouped report: `Docs/researches/groups/group-007157-8bc8030e91c7_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/Znver1/resources-sse2.s`
- Purpose: large Znver1 throughput/latency/resource test for SSE2 scalar FP, packed FP, integer SIMD, fences, cache ops, non-temporal stores, shifts, unpack/pack, and MMX/XMM transfer instructions.
- Important configuration: same `llvm-mca`/`FileCheck` harness as the SSE1 file, but this file is much broader and validates both instruction metrics and aggregate port pressure for a long SSE2 corpus.
- Notable visible behavior: compare-immediate aliases normalize (`cmppd $0` -> `cmpeqpd`, `cmpsd $0` -> `cmpeqsd`); side-effect ops are explicitly marked (`clflush`, `lfence`, `mfence`, `maskmovdqu`); scalar/vector conversions and shifts show distinct latencies/throughputs and often different resource usage from simple boolean/arithmetic ops.
- Dependencies/integration role: exercises the X86 Znver1 scheduler model across many instruction classes that share ports differently, so it acts as a wide regression net for backend itinerary changes.
- Risks/study notes: this file is especially drift-prone because a single scheduler tweak can update many rows and the per-iteration totals; MMX and XMM variants coexist and should be read separately; some instructions have very high modeled latency (`sqrt*`, `div*`, string-like/microcoded ops absent here) but still only one uOp in the check format, so `llvm-mca` output must be read as model data, not literal hardware decomposition.
