# Research: sources/perfetto/protos/perfetto/trace/track_event/track_descriptor.proto

Source group: `group-007477-011ef96044b2`
Grouped report: `Docs/researches/groups/group-007477-011ef96044b2_research.md`

## `sources/perfetto/protos/perfetto/trace/track_event/track_descriptor.proto`
Purpose: defines tracks used by TrackEvents and their hierarchy/merging semantics. Important symbols: `uuid`, `parent_uuid`, name/static-name/atrace-name oneof, `process`, `thread`, `counter`, `disallow_merging_with_system_tracks`, `child_ordering`, `sibling_order_rank`, `SiblingMergeBehavior`, `sibling_merge_key`. Dependencies: imports generic and Chrome process/thread descriptors plus `counter_descriptor.proto`. Integration role: paired with `TrackEvent.track_uuid` to form the stable public instrumentation model. Risks/study: parent/thread/process interaction and sibling-merge rules are complex and heavily documented; this is a major analysis/UI contract.
