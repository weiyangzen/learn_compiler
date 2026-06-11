# Research: sources/perfetto/protos/perfetto/metrics/android/dvfs_metric.proto

Source group: `group-007473-5d893d56424b`
Grouped report: `Docs/researches/groups/group-007473-5d893d56424b_research.md`

## `sources/perfetto/protos/perfetto/metrics/android/dvfs_metric.proto`
Simple frequency-residency metric for DVFS, centered on `FrequencyResidency` and repeated `BandStat`. No imports. Integration role is summarized residency from clock-rate traces; main risk is that percentages and durations are derived metrics whose denominator is implicit.
