# Research: sources/perfetto/src/trace_processor/metrics/sql/android/android_cpu.sql

Source group: `group-007518-0005e3ff07e6`
Grouped report: `Docs/researches/groups/group-007518-0005e3ff07e6_research.md`

## `sources/perfetto/src/trace_processor/metrics/sql/android/android_cpu.sql`
Purpose: assembles a hierarchical CPU usage metric by thread, process, core, and core type from precomputed per-core runtime/frequency stats.

Important symbols/configuration: runs `android_cpu_agg.sql`, `android_cpu_raw_metrics_per_core.sql`, and `process_metadata.sql`; builds `metrics_per_core_type`, `core_proto_per_thread`, `thread_proto_per_process`, process-level core/core-type metrics, and final `AndroidCpuMetric`.

Dependencies/integration: depends on `raw_metrics_per_core`, `thread`, `process`, and `process_metadata`.

Risks: integer math and unit conversions are subtle but documented; requires non-empty process/thread joins for final inclusion.

Study notes: layered composition file; follow the views in order to understand how low-level spans become nested process/thread protos.
