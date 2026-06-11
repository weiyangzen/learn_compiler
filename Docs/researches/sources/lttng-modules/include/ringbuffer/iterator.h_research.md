# Research: sources/lttng-modules/include/ringbuffer/iterator.h

Source group: `group-007304-952e099d24af`
Grouped report: `Docs/researches/groups/group-007304-952e099d24af_research.md`

## `sources/lttng-modules/include/ringbuffer/iterator.h`
Iterator API for record-by-record traversal of ring-buffer data. It exposes per-buffer and per-channel “next record” flows, current-record copying, iterator open/release, and payload file operations.
Important symbols are `lib_ring_buffer_get_next_record`, `channel_get_next_record`, `read_current_record`, and iterator lifecycle functions. It depends on backend/frontend/VFS headers. Integration role is sequential offline or live consumption above raw subbuffer access.
