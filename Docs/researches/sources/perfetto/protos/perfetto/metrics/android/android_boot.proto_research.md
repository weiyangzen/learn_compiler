# Research: sources/perfetto/protos/perfetto/metrics/android/android_boot.proto

Source group: `group-007473-5d893d56424b`
Grouped report: `Docs/researches/groups/group-007473-5d893d56424b_research.md`

## `sources/perfetto/protos/perfetto/metrics/android/android_boot.proto`
Large boot-analysis output schema mixing high-level durations, launcher startup, process start aggregation, GC aggregation, oom-adjuster transitions, and broadcast summaries. It has no imports, so it is self-contained despite being semantically dense. Main risks are breadth and duplicated concepts: many nested aggregates encode similarly shaped statistics, so query and consumer naming discipline matters.
