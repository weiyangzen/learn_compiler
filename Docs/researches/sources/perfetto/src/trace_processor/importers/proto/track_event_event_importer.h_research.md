# Research: sources/perfetto/src/trace_processor/importers/proto/track_event_event_importer.h

Source group: `group-007516-078a7a293bcb`
Grouped report: `Docs/researches/groups/group-007516-078a7a293bcb_research.md`

## `sources/perfetto/src/trace_processor/importers/proto/track_event_event_importer.h`
Monolithic inline importer for a single `TrackEvent`, converting decoded packet data plus sequence state into slices, counters, flows, metadata, raw legacy events, Android log rows, screenshots, callstacks, and per-event args. Important symbols are the dispatching `Import()` method, category/name resolution from interned data, track association helpers (`ParseTrackAssociation*` and legacy fallback logic), flow handling, callstack import through `StackProfileSequenceState`, and rich arg parsing for source locations, task execution, log messages, histogram names, screenshots, and debug annotations. Integration role is central to modern Perfetto event import, bridging `TrackEventParser`/`TrackEventTracker` and many storage tables; major risks are complexity from legacy Chromium semantics, heavy dependence on correct sequence-scoped interned data and descriptor tracks, large base64 screenshot args inflating storage, and many malformed-input paths that degrade into stats/errors while continuing partial import.
