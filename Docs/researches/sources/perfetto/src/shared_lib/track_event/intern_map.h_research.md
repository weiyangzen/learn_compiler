# Research: sources/perfetto/src/shared_lib/track_event/intern_map.h

Source group: `group-007496-f16eb8dd96e7`
Grouped report: `Docs/researches/groups/group-007496-f16eb8dd96e7_research.md`

## `sources/perfetto/src/shared_lib/track_event/intern_map.h`
Purpose: data structure for mapping arbitrary typed byte sequences to stable per-type iids. Important symbols are `InternMap`, `FindOrAssignRes`, and the move-only `Key` class with inline / non-owned / owned storage modes; integration role is ABI-relevant because emitted iid reuse depends on this exact value-equality/hash behavior; risks/study notes: the class is not thread-safe, inline storage is only for values smaller than `sizeof(uint64_t)`, and memory ownership is subtle but explicit.
