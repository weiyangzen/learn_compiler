# Research: sources/perfetto/protos/perfetto/metrics/android/powrails_metric.proto

Source group: `group-007474-cf9faaed58d7`
Grouped report: `Docs/researches/groups/group-007474-cf9faaed58d7_research.md`

## `sources/perfetto/protos/perfetto/metrics/android/powrails_metric.proto`
Purpose: represents power-rail energy samples and average derived power. Key symbols: `AndroidPowerRails.PowerRails`, nested repeated `EnergyData` (`timestamp_ms`, `energy_uws`), per-rail `avg_used_power_mw`, and global `avg_total_used_power_mw`. Dependencies/integration: exposed via `TraceMetrics.android_powrails`. Risks/study notes: comments define units but field names do not always encode them consistently; repeated raw samples can be large compared with summary-only metrics.
