# Research: sources/lttng-modules/include/ringbuffer/frontend_internal.h

Source group: `group-007304-952e099d24af`
Grouped report: `Docs/researches/groups/group-007304-952e099d24af_research.md`

## `sources/lttng-modules/include/ringbuffer/frontend_internal.h`
Internal synchronization and layout helpers for the ring buffer frontend. It provides offset/subbuffer math, timestamp compression overflow detection, declarations for slow paths, reader push/clear helpers, and delivery checks.
Important symbols are the offset helpers (`buf_offset`, `subbuf_offset`, `subbuf_align`, `subbuf_index`), `save_last_timestamp`, `last_timestamp_overflow`, `lib_ring_buffer_reserve_push_reader`, `lib_ring_buffer_check_deliver`, and `lib_ring_buffer_write_commit_counter`. Integration role is algorithmic glue for both write and read paths. Risk is high because these inline helpers encode the core wait-free invariants.
