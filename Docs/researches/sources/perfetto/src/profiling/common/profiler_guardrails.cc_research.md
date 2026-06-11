# Research: sources/perfetto/src/profiling/common/profiler_guardrails.cc

Source group: `group-007488-f99ee87c6b49`
Grouped report: `Docs/researches/groups/group-007488-f99ee87c6b49_research.md`

## `sources/perfetto/src/profiling/common/profiler_guardrails.cc`
- Purpose: runtime CPU and memory guardrail enforcement for profiler daemons.
- Important symbols: `GetCputimeSecForCurrentProcess`, `ProfilerMemoryGuardrails`, `ProfilerCpuGuardrails`, and `GuardrailConfig` consumers `IsOverMemoryThreshold` / `IsOverCpuThreshold`.
- Dependencies/integration: CPU time comes from `/proc/self/stat` via `ReadProcStat`; memory comes from `GetRssAnonAndSwap` over `/proc/self/status`. Intended to shut profilers down when resource budgets are exceeded.
- Risks/study notes: CPU guardrail assumes a valid starting CPU sample exists and `PERFETTO_CHECK`s otherwise; memory guardrails silently disable themselves if usage cannot be read.
