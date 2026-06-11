# Research: sources/perfetto/src/profiling/common/profiler_guardrails.h

Source group: `group-007488-f99ee87c6b49`
Grouped report: `Docs/researches/groups/group-007488-f99ee87c6b49_research.md`

## `sources/perfetto/src/profiling/common/profiler_guardrails.h`
- Purpose: declarations for resource guardrail helpers and config struct.
- Important symbols: `GuardrailConfig` (`cpu_guardrail_sec`, `cpu_start_secs`, `memory_guardrail_kb`), `ProfilerCpuGuardrails`, and `ProfilerMemoryGuardrails`.
- Dependencies/integration: exposed to profiling daemons that periodically re-evaluate self-resource usage.
- Risks/study notes: configuration uses optional start time for CPU, reflecting that CPU deltas are relative, not absolute; callers must seed it correctly.
