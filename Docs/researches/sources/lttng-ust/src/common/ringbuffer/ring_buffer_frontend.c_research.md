# Research: sources/lttng-ust/src/common/ringbuffer/ring_buffer_frontend.c

Source group: `group-007371-602a8cac89d3`
Grouped report: `Docs/researches/groups/group-007371-602a8cac89d3_research.md`

## `sources/lttng-ust/src/common/ringbuffer/ring_buffer_frontend.c`
- Purpose: main slow-path/control logic for UST ring buffers: channel/buffer creation and teardown, reader access, timer-driven flush/wakeup, sub-buffer switching, reservation fallback, delivery, and diagnostics.
- Important symbols: `lib_ring_buffer_reset`, `channel_create`, `channel_destroy`, `lib_ring_buffer_get_subbuf`/`put_subbuf`, `lib_ring_buffer_snapshot`, `lib_ring_buffer_reserve_slow`, `lib_ring_buffer_switch_slow`, `lib_ring_buffer_check_deliver_slow`, timer helpers around `LTTNG_UST_RB_SIG_*`, and crash-dump ABI setup in `init_crash_abi`.
- Dependencies/configuration: driven by `struct lttng_ust_ring_buffer_config` callbacks (`buffer_begin/end`, `record_header_size`, clock read, header field locators), shared-memory helpers from `shm.h`, atomics via `vatomic.h`/URCU, CPU topology from `smp.h`, and backend helpers from `backend.h`/`frontend.h`.
- Integration role: bridges channel metadata/control-plane setup with the backend page storage and the consumer/sessiond side through exported shm fds, wakeup pipes, and a crash ABI layout describing in-memory buffer structures.
- Risks: correctness is dominated by memory ordering and retry loops; many paths assume exactly one active reader; timer teardown relies on a dedicated signal thread and quiescent-state handshake; partial writer failure between reserve/commit can stall a sub-buffer and force event drops.
- Study notes: read this alongside backend ownership/id helpers and commit-counter semantics; the comments around reserve/commit imbalance, `cc_sb` two-phase delivery, and lazy padding are key to understanding overwrite/discard behavior.
