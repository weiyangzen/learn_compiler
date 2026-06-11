# Research: sources/llvm-project/llvm/test/tools/llvm-mca/X86/IceLakeServer/resources-prefetchw.s

Source group: `group-007122-a9ccea0bc6ed`
Grouped report: `Docs/researches/groups/group-007122-a9ccea0bc6ed_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/IceLakeServer/resources-prefetchw.s`
Purpose: regression for `prefetch` and `prefetchw` instruction-table metadata. Important symbols/config: both single-memory forms are modeled identically at 1 uOp, 5-cycle latency, 0.50 throughput, with both `MayLoad` and `MayStore`. Dependencies/integration: checks that prefetch class instructions are recognized and resource-accounted rather than treated as pure no-ops. Risks/study notes: hardware effects are highly implementation-specific, so the main value is stable categorization, not cycle-accurate performance prediction.
