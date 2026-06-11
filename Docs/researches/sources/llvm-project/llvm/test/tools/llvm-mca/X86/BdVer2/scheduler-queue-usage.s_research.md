# Research: sources/llvm-project/llvm/test/tools/llvm-mca/X86/BdVer2/scheduler-queue-usage.s

Source group: `group-007095-c2d6ab003854`
Grouped report: `Docs/researches/groups/group-007095-c2d6ab003854_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/BdVer2/scheduler-queue-usage.s`
- Purpose: scheduler-statistics test showing how a two-instruction block (`vmulps` load-op + `add`) occupies BdVer2 scheduler queues.
- Important configuration: `-iterations=1 -scheduler-stats`; checks include total cycles/uops, scheduler issue histogram, queue usage table, and per-instruction resource pressure.
- Important symbols/data: queue groups are summarized as `PdEX`, `PdFPU`, `PdLoad`, `PdStore`; `vmulps (%rsi), %xmm0, %xmm0` consumes load/FPU capacity while `addq` uses integer execution.
- Dependencies/integration: validates the higher-level scheduler accounting path in `llvm-mca`, not just per-instruction tables.
- Risks/study notes: only one iteration means the result is about single-block occupancy, not steady-state throughput; useful for understanding queue attribution and buffer sizing on BdVer2.
