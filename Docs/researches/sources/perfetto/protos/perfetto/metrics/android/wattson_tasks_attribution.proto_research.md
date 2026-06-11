# Research: sources/perfetto/protos/perfetto/metrics/android/wattson_tasks_attribution.proto

Source group: `group-007474-cf9faaed58d7`
Grouped report: `Docs/researches/groups/group-007474-cf9faaed58d7_research.md`

## `sources/perfetto/protos/perfetto/metrics/android/wattson_tasks_attribution.proto`
Purpose: attributes Wattson-estimated energy/power to tasks within periods. Key symbols: `AndroidWattsonTasksAttributionMetric`, repeated `AndroidWattsonTaskPeriodInfo`, and `AndroidWattsonTaskInfo` with active energy, idle-transition energy, totals, thread/process/package names, and IDs. Dependencies/integration: imported into `metrics.proto` for trace/marker/startup/atrace task attribution fields. Risks/study notes: attribution is aggregate and explanatory rather than raw measurement; names and IDs are optional, so some rows may only be partially identifiable.
