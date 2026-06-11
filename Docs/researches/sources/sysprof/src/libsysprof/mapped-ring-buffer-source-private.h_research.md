# Research: sources/sysprof/src/libsysprof/mapped-ring-buffer-source-private.h

Source group: `group-007633-5c91ac14cdfc`
Grouped report: `Docs/researches/groups/group-007633-5c91ac14cdfc_research.md`

## `sources/sysprof/src/libsysprof/mapped-ring-buffer-source-private.h`
- Purpose: private bridge API exposing GLib `GSource` creation for `MappedRingBuffer`.
- Important symbols/config: `mapped_ring_buffer_create_source()` and `_full()` attach a drain callback to the main loop; autoptr cleanup is defined for `MappedRingBuffer`.
- Dependencies/integration: private-only header for `mapped-ring-buffer-source.c` and Unix control-FD recording.
- Risks/study notes: source ID return values are later used for explicit `g_source_remove()`, so callers own lifecycle discipline.
