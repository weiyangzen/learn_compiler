# Research: sources/perfetto/protos/perfetto/metrics/android/hwcomposer.proto

Source group: `group-007473-5d893d56424b`
Grouped report: `Docs/researches/groups/group-007473-5d893d56424b_research.md`

## `sources/perfetto/protos/perfetto/metrics/android/hwcomposer.proto`
Large HWC metric covering layer composition counts, validation-path counts, execution times, DPU vote metrics, and per-display replicas of most totals. No imports. Integration-wise this is display-pipeline performance output; risks are breadth, duplicated global/per-display fields, and interpretation of non-weighted vs weighted averages from comments.
