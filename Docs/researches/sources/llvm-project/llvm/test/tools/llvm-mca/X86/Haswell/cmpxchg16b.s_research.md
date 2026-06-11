# Research: sources/llvm-project/llvm/test/tools/llvm-mca/X86/Haswell/cmpxchg16b.s

Source group: `group-007112-e31957bf56f0`
Grouped report: `Docs/researches/groups/group-007112-e31957bf56f0_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/Haswell/cmpxchg16b.s`
- Purpose: stress test for Haswell modeling of `cmpxchg16b` with timeline and dispatch statistics enabled.
- Important configuration: `-timeline -timeline-max-iterations=3 -dispatch-stats`; checks include dynamic dispatch stall cycles and per-cycle dispatched-uOp distribution in addition to the normal tables.
- Important symbols/patterns: single instruction `cmpxchg16b (%rsi)`; expected metadata is heavy: `19` uOps, `22` latency, `4.00` reciprocal throughput, both load and store.
- Dependencies/integration: validates not only per-instruction scheduling info but also retirement pressure and dispatch behavior in `llvm-mca`’s Haswell backend.
- Risks: this is highly sensitive to micro-op decomposition changes; the stall breakdown shows `RCU` pressure dominating, so any retire-token model change will rewrite a large part of the expected output.
- Study notes: useful file for understanding `llvm-mca` beyond lat/throughput tables, because it exposes how a single macro-instruction can become a retire-bound pipeline bottleneck.
