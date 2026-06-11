# Research: sources/lttng-modules/src/lib/ringbuffer/ring_buffer_splice.c

Source group: `group-007305-9be76163890a`
Grouped report: `Docs/researches/groups/group-007305-9be76163890a_research.md`

## `sources/lttng-modules/src/lib/ringbuffer/ring_buffer_splice.c`
Purpose: zero-copy-ish splice path for exporting subbuffer pages to pipes/files. Important symbols: `vfs_lib_ring_buffer_no_llseek`, `lib_ring_buffer_splice_read`, `subbuf_splice_actor`, pipe buffer ops, and page-release callbacks; the actor replaces each exported page with a freshly allocated zeroed page in the buffer. Dependencies/integration: depends on read-side subbuffer ownership from frontend and Linux splice APIs, with kernel-version-specific `pipe_buf_operations` layouts. Risks/study notes: ABI requires page-aligned offsets/lengths, allocation failure truncates progress, and page replacement means splice semantics are tightly coupled to reader exclusivity.
