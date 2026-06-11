# Research: sources/perfetto/protos/perfetto/metrics/android/android_garbage_collection_unagg_metric.proto

Source group: `group-007473-5d893d56424b`
Grouped report: `Docs/researches/groups/group-007473-5d893d56424b_research.md`

## `sources/perfetto/protos/perfetto/metrics/android/android_garbage_collection_unagg_metric.proto`
Per-GC-event output schema with timing, reclaimed memory, heap bounds, scheduling-state durations, identity fields, and optional `AndroidProcessMetadata`. This is the event-level companion to aggregated GC stats. Risks are schema verbosity and typoed comments/field descriptions, but the more important technical note is that it exposes both wall and CPU/runtime views for each GC.
