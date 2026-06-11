# Research: sources/perfetto/src/trace_processor/importers/ftrace/virtio_video_tracker.h

Source group: `group-007509-79aade11814a`
Grouped report: `Docs/researches/groups/group-007509-79aade11814a_research.md`

## `sources/perfetto/src/trace_processor/importers/ftrace/virtio_video_tracker.h`
- Purpose: declaration of the virtio-video parser and its cached metadata ids.
- Important symbols: `FieldsStringIds` centralizes arg-key interning; `command_names_` stores command id to display name mapping.
- Dependencies/integration: inherits `Destructible`; uses generated decoder type in `AddCommandSliceArgs`.
- Risks/study notes: visible API has no PID input because implementation models queue/command activity by stream/queue, not by thread/process.
