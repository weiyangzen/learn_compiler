# Research: sources/perfetto/protos/perfetto/metrics/android/android_frame_timeline_metric.proto

Source group: `group-007473-5d893d56424b`
Grouped report: `Docs/researches/groups/group-007473-5d893d56424b_research.md`

## `sources/perfetto/protos/perfetto/metrics/android/android_frame_timeline_metric.proto`
Frame timeline summary schema importing `process_metadata.proto`, with global and per-process frame/jank statistics and nested `JankTypeMetric`. Important fields cover missed frames, weighted missed frames, duration percentiles, dropped frames, and breakdown by present type. This is a core Android UI performance output; risks are semantic overlap with CUJ metrics and maintaining consistency across weighted/unweighted counters.
