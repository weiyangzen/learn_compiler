# Research: sources/perfetto/protos/perfetto/common/track_event_descriptor.proto

Source group: `group-007470-0be6f03702f3`
Grouped report: `Docs/researches/groups/group-007470-0be6f03702f3_research.md`

## `sources/perfetto/protos/perfetto/common/track_event_descriptor.proto`
- Purpose: advertise available track-event categories.
- Important symbols: `TrackEventCategory` with `name`, `description`, `tags`; `TrackEventDescriptor.available_categories`.
- Integration role: producer capability metadata for category discovery/filtering.
- Risks: category/tag strings are user-facing and likely feed config UIs.
