# Research: sources/lttng-modules/include/ringbuffer/frontend.h

Source group: `group-007304-952e099d24af`
Grouped report: `Docs/researches/groups/group-007304-952e099d24af_research.md`

## `sources/lttng-modules/include/ringbuffer/frontend.h`
Read-side/channel-management API for the ring buffer. It declares channel creation/destruction, read-open/release, snapshot/get-subbuf/put-subbuf workflows, resets, and many read-side counter accessors.
Important symbols are `channel_create`, `channel_destroy`, `for_each_channel_cpu`, `lib_ring_buffer_snapshot*`, `lib_ring_buffer_get_subbuf`, `lib_ring_buffer_put_subbuf`, `lib_ring_buffer_get_next_subbuf`, and finalized/disabled/status helpers. It depends on `frontend_internal.h`. Integration role is consumer-facing access to stream data and control.
