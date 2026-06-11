# Research: sources/perfetto/protos/perfetto/metrics/android/android_oom_adjuster_metric.proto

Source group: `group-007473-5d893d56424b`
Grouped report: `Docs/researches/groups/group-007473-5d893d56424b_research.md`

## `sources/perfetto/protos/perfetto/metrics/android/android_oom_adjuster_metric.proto`
Encodes OOM-adjuster transition counts and bucket-duration aggregates in three grouping modes plus duration stats by reason. It is self-contained and structurally parallels the OOM-adjuster portions embedded in `android_boot.proto`. Main risk is duplicated schema concepts across files, which can drift if one evolves and the other does not.
