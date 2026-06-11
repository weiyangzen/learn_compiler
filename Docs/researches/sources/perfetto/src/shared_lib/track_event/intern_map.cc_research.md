# Research: sources/perfetto/src/shared_lib/track_event/intern_map.cc

Source group: `group-007496-f16eb8dd96e7`
Grouped report: `Docs/researches/groups/group-007496-f16eb8dd96e7_research.md`

## `sources/perfetto/src/shared_lib/track_event/intern_map.cc`
Purpose: implementation of per-type interning lookup/allocation. The only behavioral entry point is `InternMap::FindOrAssign`, backed by `FlatHashMap` storage and per-type last iid counters; integration role is interned string/category/debug-name deduplication for track-event packets; study note: lookup is copy-based because heterogeneous lookup is unavailable in the chosen C++ mode.
