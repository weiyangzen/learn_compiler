# Research: sources/lttng-ust/src/common/ringbuffer/frontend_internal.h

Source group: `group-007370-ce43764f8fbe`
Grouped report: `Docs/researches/groups/group-007370-ce43764f8fbe_research.md`

## `sources/lttng-ust/src/common/ringbuffer/frontend_internal.h`
- Internal math and concurrency helpers for buffer/subbuffer offsets, timestamp overflow tracking, reserve/commit slow paths, reader pushing, ownership release, lazy padding, and delivery checks.
- Important helpers include `buf_offset`/`subbuf_offset` families, `save_last_timestamp()` and overflow checks, `lib_ring_buffer_reserve_push_reader()`, `lib_ring_buffer_clear_owner_lazy_padding()`, and `lib_ring_buffer_check_deliver()`.
- Dependencies are frontend/backend types plus SHM and atomic primitives. This file encodes much of the wait-free algorithm’s invariant machinery.
- Risks/study notes: many helpers rely on exact memory-order reasoning; 32-bit and 64-bit timestamp handling diverge; and the ownership/lazy-padding handshake is subtle but central to avoiding broken subbuffers.
