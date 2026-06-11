# Research: sources/sysprof/src/libsysprof-capture/tests/test-mapped-ring-buffer.c

Source group: `group-007633-5c91ac14cdfc`
Grouped report: `Docs/researches/groups/group-007633-5c91ac14cdfc_research.md`

## `sources/sysprof/src/libsysprof-capture/tests/test-mapped-ring-buffer.c`
- Purpose: validates allocation/drain semantics, read-write mode, reserve allocation, and threaded producer/consumer behavior for `MappedRingBuffer`.
- Important symbols/config: `drain_count_cb()` and `drain_nth_cb()` validate framing/ordering; threaded test uses 100000 messages with a `done` sentinel.
- Dependencies/integration: directly targets `mapped-ring-buffer.h` and GLib threads; reader/writer split is built around sharing the reader-created FD.
- Risks/study notes: the `for` loop after the `1000000` test writes through `ptr` without a fresh `mapped_ring_buffer_allocate()` call, which looks like a test bug or at least suspicious stale-pointer reuse.
