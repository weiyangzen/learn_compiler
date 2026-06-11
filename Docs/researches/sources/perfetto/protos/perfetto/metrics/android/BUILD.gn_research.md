# Research: sources/perfetto/protos/perfetto/metrics/android/BUILD.gn

Source group: `group-007473-5d893d56424b`
Grouped report: `Docs/researches/groups/group-007473-5d893d56424b_research.md`

## `sources/perfetto/protos/perfetto/metrics/android/BUILD.gn`
Large aggregation target for Android metric output protos, all generated with the `zero` generator. It collects many metric schemas under one package for trace-processor outputs. Risk is organizational: this file is the authoritative manifest for Android metric message coverage, so omissions or reordering in code review can silently affect packaging.
