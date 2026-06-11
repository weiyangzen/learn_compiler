# Research: sources/perfetto/src/trace_processor/importers/ftrace/v4l2_tracker.h

Source group: `group-007509-79aade11814a`
Grouped report: `Docs/researches/groups/group-007509-79aade11814a_research.md`

## `sources/perfetto/src/trace_processor/importers/ftrace/v4l2_tracker.h`
- Purpose: declares the V4L2 tracker, buffer event schema, enum-string tables, and queued-buffer state.
- Important symbols: `BufferEvent` is the normalized payload shape; nested `*StringIds` structs cache interned labels and mapping logic; `QueuedBuffer` holds the originating queue slice id.
- Dependencies/integration: inherits `Destructible`, signaling ownership via `TraceProcessorContext` component infrastructure.
- Risks/study notes: hash-based queue matching depends on the chosen tuple and ignores PID/timestamp, so collisions or reused sequence/index tuples across devices are only mitigated by including `minor`.
