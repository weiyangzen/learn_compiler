# Research: sources/perfetto/src/trace_processor/metrics/sql/android/android_gpu.sql

Source group: `group-007518-0005e3ff07e6`
Grouped report: `Docs/researches/groups/group-007518-0005e3ff07e6_research.md`

## `sources/perfetto/src/trace_processor/metrics/sql/android/android_gpu.sql`
Purpose: computes GPU memory and frequency metrics globally and per process.

Important symbols/configuration: builds `global_gpu_memory_span`; runs templated `process_counter_span_view.sql` and `gpu_counter_span_view.sql`; derives process memory min/max/avg and per-frequency residency metrics, then emits `AndroidGpuMetric`.

Dependencies/integration: uses `GPU Memory` and `gpufreq` counters, `process`, and generated span tables.

Risks: global/process memory aggregation depends on exact track names and `gpu_memory` track type; weighted averages assume valid span durations.

Study notes: combines generic span-generation helpers with direct aggregation.
