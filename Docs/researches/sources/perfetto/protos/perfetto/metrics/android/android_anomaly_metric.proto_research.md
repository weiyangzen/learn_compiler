# Research: sources/perfetto/protos/perfetto/metrics/android/android_anomaly_metric.proto

Source group: `group-007473-5d893d56424b`
Grouped report: `Docs/researches/groups/group-007473-5d893d56424b_research.md`

## `sources/perfetto/protos/perfetto/metrics/android/android_anomaly_metric.proto`
Schema for anomaly detection outputs, currently only binder transaction-rate outliers. Important symbols are `Unit`, `ProcessAnomaly`, and nested `Binder` groups for max incoming/outgoing per-second counts. It is narrow but extensible; risk is that consumers may assume binder-only coverage even though comments explicitly position this as a future multi-anomaly container.
