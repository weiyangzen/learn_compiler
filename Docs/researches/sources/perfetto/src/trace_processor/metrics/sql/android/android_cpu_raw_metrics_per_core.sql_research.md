# Research: sources/perfetto/src/trace_processor/metrics/sql/android/android_cpu_raw_metrics_per_core.sql

Source group: `group-007518-0005e3ff07e6`
Grouped report: `Docs/researches/groups/group-007518-0005e3ff07e6_research.md`

## `sources/perfetto/src/trace_processor/metrics/sql/android/android_cpu_raw_metrics_per_core.sql`
Purpose: templated metric that aggregates runtime and frequency-derived cycle stats per `utid,cpu`.

Important symbols/configuration: requires `{{input_table}}` and `{{output_table}}`; joins `core_type_per_cpu`; computes `millicycles`, `mcycles`, runtime, min/max/avg freq; filters idle threads and `dur != -1`.

Dependencies/integration: run via `RUN_METRIC` from `android_cpu.sql`; requires `android/cpu_info.sql`.

Risks: template substitution is mandatory; arithmetic uses mixed integer/division scaling and assumes `SUM(dur / 1000)` is non-zero.

Study notes: clean example of reusable templated SQL metric code.
