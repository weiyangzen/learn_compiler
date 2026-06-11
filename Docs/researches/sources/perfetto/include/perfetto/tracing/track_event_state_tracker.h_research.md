# Research: sources/perfetto/include/perfetto/tracing/track_event_state_tracker.h

Source group: `group-007467-fd3bb2573b28`
Grouped report: `Docs/researches/groups/group-007467-fd3bb2573b28_research.md`

## `sources/perfetto/include/perfetto/tracing/track_event_state_tracker.h`
Purpose: stateful decoder helper for reconstructing track-event context while intercepting trace packets.

- `TrackEventStateTracker` models three layers of state:
  - `SessionState`: shared non-thread-bound tracks by UUID.
  - `SequenceState`: per-writer defaults, interned names/categories, timestamp state, clock state.
  - `Track`: per-track metadata plus stack of open slices.
- `StackFrame` captures begin-slice state, including either direct or interned name/category references.
- `ParsedTrackEvent` wraps a decoded `TrackEvent` and normalized metadata like absolute timestamp, duration, stack depth, category/name, and name hash.
- `Delegate` is the integration surface: `GetSessionState`, `OnTrackUpdated`, `OnTrackEvent`.
- Main entrypoint is `ProcessTracePacket(...)`; incremental-state refresh is factored into `UpdateIncrementalState(...)`.
- Dependencies are protobuf decoder types, protozero chars, and STL containers.
- Risks/study notes: correctness depends on callers passing the right `SequenceState` for each packet sequence; name/category storage can come from interned tables or inline fields, so consumers must respect the callback lifetime note.
