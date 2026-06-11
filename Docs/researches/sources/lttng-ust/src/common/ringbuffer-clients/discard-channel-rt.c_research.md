# Research: sources/lttng-ust/src/common/ringbuffer-clients/discard-channel-rt.c

Source group: `group-007370-ce43764f8fbe`
Grouped report: `Docs/researches/groups/group-007370-ce43764f8fbe_research.md`

## `sources/lttng-ust/src/common/ringbuffer-clients/discard-channel-rt.c`
- Minimal variant-definition file for the discard, per-channel, RT-timer-wakeup transport.
- It sets preprocessor parameters like `RING_BUFFER_MODE_TEMPLATE`, `RING_BUFFER_ALLOC_TEMPLATE`, `LTTNG_CLIENT_TYPE`, and `LTTNG_CLIENT_WAKEUP`, then includes `template.h`.
- Integration is entirely via template instantiation; the resulting symbols are the init/exit/TLS hooks named by the macros.
- Study note: behavior differences from sibling files are compile-time only: discard mode, per-channel allocation, timer wakeup.
