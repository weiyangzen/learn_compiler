# Research: sources/llvm-project/llvm/test/tools/llvm-mca/X86/Atom/resources-sse1.s

Source group: `group-007086-589ef5f18ed2`
Grouped report: `Docs/researches/groups/group-007086-589ef5f18ed2_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/Atom/resources-sse1.s`
- Purpose: large Atom regression for SSE1 plus some MMX-extension-adjacent instructions, spanning arithmetic, compares, conversions, data movement, MXCSR ops, prefetches, reciprocal/sqrt, and fences.
- Important symbols/data: checks canonicalization of compare immediates (`cmpps $0` -> `cmpeqps`, `cmpss $0` -> `cmpeqss`); heavy FP ops are much costlier (`divps`/`sqrtps` at `70` latency/throughput), while logical ops and moves are cheap (`0.50` to `1.00` throughput).
- Side-effect/configuration notes: `ldmxcsr`, `maskmovq`, `movntq`, `sfence`, and `stmxcsr` are explicitly marked with `U` or memory side effects where appropriate.
- Integration role: this is a key scheduler regression file for Atom’s SSE1 domain, and the resource table shows a clear split between simple one-port moves/logicals and balanced, high-pressure FP/compare/convert pipelines.
- Risks/study notes: breadth is strong, but failures will be noisy because many unrelated instruction families share one file; it validates table output only, not floating-point exception behavior or actual dataflow correctness.
