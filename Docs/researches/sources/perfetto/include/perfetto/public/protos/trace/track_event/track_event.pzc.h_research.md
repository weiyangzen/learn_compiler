# Research: sources/perfetto/include/perfetto/public/protos/trace/track_event/track_event.pzc.h

Source group: `group-007465-f0e78582ac54`
Grouped report: `Docs/researches/groups/group-007465-f0e78582ac54_research.md`

## `sources/perfetto/include/perfetto/public/protos/trace/track_event/track_event.pzc.h`
Generated C schema for `TrackEvent`, `TrackEventDefaults`, legacy compatibility messages, and internable `EventName`/`EventCategory`. Important symbols are `Type`, counter-related fields, flow/correlation fields, debug annotations, numerous Chrome extension submessages, time deltas/absolutes, and legacy async/instant metadata. This header is the direct schema contract used by public C macros in `te_macros.h` and low-level helpers in `track_event.h`; it depends on many forward-declared extension message types. Study note: there is deliberate coexistence of interned and inline forms for categories/names/callstacks/source locations, so incremental-state handling is central to efficient emission.
