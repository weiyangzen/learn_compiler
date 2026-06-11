# Research: sources/perfetto/protos/perfetto/metrics/android/android_broadcasts_metric.proto

Source group: `group-007473-5d893d56424b`
Grouped report: `Docs/researches/groups/group-007473-5d893d56424b_research.md`

## `sources/perfetto/protos/perfetto/metrics/android/android_broadcasts_metric.proto`
Aggregated broadcast metric with count and duration breakdowns by intent and process. Standalone schema; essentially a trimmed, broadcast-only subset of similar structures seen in `android_boot.proto`. Risk is naming/typo stability (`brodcast_*` fields are misspelled but fixed ABI once published).
