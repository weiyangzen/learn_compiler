# Research: sources/perfetto/src/trace_processor/importers/ftrace/virtio_video_tracker.cc

Source group: `group-007509-79aade11814a`
Grouped report: `Docs/researches/groups/group-007509-79aade11814a_research.md`

## `sources/perfetto/src/trace_processor/importers/ftrace/virtio_video_tracker.cc`
- Purpose: parses virtio-video queue and command events into compressed tracks, resource queue slices, and fixed-duration command/request markers.
- Important symbols: `kQueueEventBlueprint` scopes queue slices by `(stream_id, queue_type)` and `resource_id`; `kCommandBlueprint` scopes synthetic request/response command slices by `(stream_id, is_response)`; `command_names_` maps command ids to interned names; `AddCommandSliceArgs` attaches stream/resource/queue/data-size/timestamp metadata to resource queue completion.
- Dependencies/integration: uses `TrackCompressor`, `SliceTracker`, `TrackTracker`, args insertion, and pbzero `virtio_video` events.
- Risks/study notes: command events do not pair begin/end; they are emitted as fixed `kVirtioVideoCmdDuration` scoped slices. Unknown queue or command types degrade to `"Unknown"` rather than erroring.
