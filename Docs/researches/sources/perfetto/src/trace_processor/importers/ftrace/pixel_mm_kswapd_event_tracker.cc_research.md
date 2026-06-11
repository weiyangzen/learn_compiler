# Research: sources/perfetto/src/trace_processor/importers/ftrace/pixel_mm_kswapd_event_tracker.cc

Source group: `group-007509-79aade11814a`
Grouped report: `Docs/researches/groups/group-007509-79aade11814a_research.md`

## `sources/perfetto/src/trace_processor/importers/ftrace/pixel_mm_kswapd_event_tracker.cc`
- Purpose: tracks Pixel memory-management `kswapd` efficiency as slices on the waking thread’s track.
- Important symbols: `ParsePixelMmKswapdWake` begins a `kswapd_efficiency` slice on the thread track; `ParsePixelMmKswapdDone` ends it and attaches pages scanned/reclaimed/allocated plus rounded efficiency percentage when available.
- Dependencies/integration: uses `ProcessTracker`, `TrackTracker`, `SliceTracker`, and pbzero `pixel_mm` event decoding.
- Risks/study notes: efficiency divides reclaimed by scanned only when both fields exist, but there is no explicit zero-denominator guard in the visible code. Matching relies on thread-local begin/end ordering.
