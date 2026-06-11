# Research: sources/perfetto/protos/perfetto/metrics/android/lmk_reason_metric.proto

Source group: `group-007473-5d893d56424b`
Grouped report: `Docs/researches/groups/group-007473-5d893d56424b_research.md`

## `sources/perfetto/protos/perfetto/metrics/android/lmk_reason_metric.proto`
LMK root-cause/context metric importing `process_metadata.proto`, with repeated `Lmk` snapshots that include ion heap size and a list of process memory states present at kill time. This complements `lmk_metric.proto` by preserving surrounding state. Main risk is output size and the fact that “reason” is inferred from contextual process inventory rather than an explicit cause enum.
