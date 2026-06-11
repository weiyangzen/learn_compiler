# Research: sources/perfetto/protos/perfetto/metrics/android/binder_metric.proto

Source group: `group-007473-5d893d56424b`
Grouped report: `Docs/researches/groups/group-007473-5d893d56424b_research.md`

## `sources/perfetto/protos/perfetto/metrics/android/binder_metric.proto`
Rich binder analysis output with per-process counts and unaggregated transaction breakdowns including client/server identity, durations, OOM/package metadata, thread-state breakdowns, blocked functions, and logical reasons. No imports, so all structure is local. This is one of the denser metrics ABIs; risks are schema complexity, reserved-field history, and keeping client/server timing semantics clear.
