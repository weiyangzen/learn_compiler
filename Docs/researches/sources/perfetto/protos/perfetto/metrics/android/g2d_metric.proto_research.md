# Research: sources/perfetto/protos/perfetto/metrics/android/g2d_metric.proto

Source group: `group-007473-5d893d56424b`
Grouped report: `Docs/researches/groups/group-007473-5d893d56424b_research.md`

## `sources/perfetto/protos/perfetto/metrics/android/g2d_metric.proto`
G2D hardware/software frame-processing metric with per-instance and rolled-up counts/duration summaries, plus reserved old ns fields. No imports. Main study point is the split between `g2d_hw` and `g2d_sw` plus ABI-preserving use of `reserved` after field-type changes.
