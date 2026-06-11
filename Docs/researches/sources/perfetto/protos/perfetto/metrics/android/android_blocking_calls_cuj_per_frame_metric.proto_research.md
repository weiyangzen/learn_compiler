# Research: sources/perfetto/protos/perfetto/metrics/android/android_blocking_calls_cuj_per_frame_metric.proto

Source group: `group-007473-5d893d56424b`
Grouped report: `Docs/researches/groups/group-007473-5d893d56424b_research.md`

## `sources/perfetto/protos/perfetto/metrics/android/android_blocking_calls_cuj_per_frame_metric.proto`
Similar to the prior file, but aggregates blocking-call behavior per frame within jank CUJs using `AndroidBlockingCallPerFrame`. Dependencies are `android_blocking_call_per_frame.proto` and `process_metadata.proto`. Study note: aggregation is by CUJ name rather than per-instance ID, which can affect downstream interpretation.
