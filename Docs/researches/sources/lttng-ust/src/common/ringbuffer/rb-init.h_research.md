# Research: sources/lttng-ust/src/common/ringbuffer/rb-init.h

Source group: `group-007370-ce43764f8fbe`
Grouped report: `Docs/researches/groups/group-007370-ce43764f8fbe_research.md`

## `sources/lttng-ust/src/common/ringbuffer/rb-init.h`
- Declares ring-buffer subsystem initialization helpers.
- Exposes hidden `lttng_ringbuffer_alloc_tls()` and `lttng_ust_ringbuffer_set_allow_blocking()`.
- Integration role is process/thread startup and behavior configuration for the ring-buffer runtime.
- Study note: implementation is not shown, so only the required initialization surface is visible.
