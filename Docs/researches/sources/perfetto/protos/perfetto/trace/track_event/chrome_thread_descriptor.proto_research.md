# Research: sources/perfetto/protos/perfetto/trace/track_event/chrome_thread_descriptor.proto

Source group: `group-007477-011ef96044b2`
Grouped report: `Docs/researches/groups/group-007477-011ef96044b2_research.md`

## `sources/perfetto/protos/perfetto/trace/track_event/chrome_thread_descriptor.proto`
Purpose: Chrome-specific thread metadata paired with `ThreadDescriptor`. Important symbols: `thread_type`, `legacy_sort_index`, `is_sandboxed_tid`. Integration role: embedded in `TrackDescriptor.chrome_thread`. Risks/study: sandboxed TID semantics are Linux/Chrome-version specific; comments mention M140 introduction.
