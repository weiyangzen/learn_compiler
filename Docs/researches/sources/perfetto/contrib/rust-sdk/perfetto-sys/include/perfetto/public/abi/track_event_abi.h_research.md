# Research: sources/perfetto/contrib/rust-sdk/perfetto-sys/include/perfetto/public/abi/track_event_abi.h

Source group: `group-007458-22605e44c83b`
Grouped report: `Docs/researches/groups/group-007458-22605e44c83b_research.md`

## `sources/perfetto/contrib/rust-sdk/perfetto-sys/include/perfetto/public/abi/track_event_abi.h`
Base C ABI for track-event categories, timestamps, registered tracks, and event types. Important symbols include `PerfettoTeInit`, `PerfettoTeCategoryDescriptor`, category registration/publishing/callback APIs, `PerfettoTeGetTimestamp`, `perfetto_te_process_track_uuid`, and the `PerfettoTeType` enum. This is the foundational ABI that both high-level and low-level event emission layers build on.
