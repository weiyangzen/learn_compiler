# Research: sources/perfetto/protos/perfetto/metrics/android/batt_metric.proto

Source group: `group-007473-5d893d56424b`
Grouped report: `Docs/researches/groups/group-007473-5d893d56424b_research.md`

## `sources/perfetto/protos/perfetto/metrics/android/batt_metric.proto`
Battery metric schema with time-series `BatteryCounters`, summary `BatteryAggregates`, and repeated suspend periods. No imports. It combines raw-ish telemetry and derived aggregates; risks are unit handling and dependence on specific trace sources like `power/suspend_resume` for some fields.
