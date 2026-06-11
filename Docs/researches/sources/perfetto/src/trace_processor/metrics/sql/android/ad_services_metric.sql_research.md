# Research: sources/perfetto/src/trace_processor/metrics/sql/android/ad_services_metric.sql

Source group: `group-007518-0005e3ff07e6`
Grouped report: `Docs/researches/groups/group-007518-0005e3ff07e6_research.md`

## `sources/perfetto/src/trace_processor/metrics/sql/android/ad_services_metric.sql`
Purpose: emits `AdServicesMetric` from selected latency slices.

Important symbols/configuration: helper function `GET_LATENCY(tag)` returns longest matching slice duration in ms; builds repeated proto fields for UI, App Set ID, Ad ID, and ODP metrics.

Dependencies/integration: depends on `slices` table and proto-constructor SQL functions like `AdServicesMetric(...)` and `RepeatedField(...)`.

Risks: uses `ORDER BY dur DESC LIMIT 1`, so only worst-case latency per tag is reported; silent `NULL` propagation if slices are absent.

Study notes: compact example of direct slice-name-to-proto mapping.
