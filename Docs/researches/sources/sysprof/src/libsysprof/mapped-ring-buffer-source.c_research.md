# Research: sources/sysprof/src/libsysprof/mapped-ring-buffer-source.c

Source group: `group-007633-5c91ac14cdfc`
Grouped report: `Docs/researches/groups/group-007633-5c91ac14cdfc_research.md`

## `sources/sysprof/src/libsysprof/mapped-ring-buffer-source.c`
- Purpose: implements a custom `GSource` that drains a `MappedRingBuffer` when data is available.
- Important symbols/config: `MappedRingSource` stores buffer ref, callback, user data, and destroy notify; `prepare()` uses a 5ms timeout fallback; `finalize()` does one final drain before cleanup.
- Dependencies/integration: depends on `mapped_ring_buffer_is_empty()`/`drain()` and GLib main-context APIs; used by control-FD ring ingestion.
- Risks/study notes: `dispatch()` ignores the generic `callback`/`user_data` parameters and always uses stored callback state; `finalize()` draining during teardown is useful for loss reduction but can surprise callers if callbacks have side effects.
