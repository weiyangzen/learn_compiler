# Research: sources/lttng-modules/src/lib/ringbuffer/ring_buffer_iterator.c

Source group: `group-007305-9be76163890a`
Grouped report: `Docs/researches/groups/group-007305-9be76163890a_research.md`

## `sources/lttng-modules/src/lib/ringbuffer/ring_buffer_iterator.c`
Purpose: sequential/fusion-merge reader over one buffer or a per-CPU channel, including file `read()` implementations. Important symbols: `lib_ring_buffer_get_next_record`, `channel_get_next_record`, iterator open/release/reset functions, hotplug iterator init hooks, heap-based merge ordering by timestamp, and payload file operations. Dependencies/integration: depends on frontend buffer get/put APIs, priority heap, wait queues, and VFS helpers; per-CPU channels use a “push” model with quiescent-state waiting, while per-channel buffers can actively flush. Risks/study notes: iterator state machine (`ITER_*`) must stay consistent with other outputs, and timestamp ordering warnings indicate real-time/latency assumptions rather than a hard correctness proof.
